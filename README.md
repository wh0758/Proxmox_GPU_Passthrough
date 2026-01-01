# Proxmox GPU Passthrough (RTX 4060 Laptop)

本项目记录了如何在 **HP Omen 16 (暗影精灵 9/10)** 笔记本电脑上，利用 Proxmox VE (PVE) 搭建 Windows 10 虚拟机，并直通 **NVIDIA RTX 4060 Laptop** 显卡。

特别针对笔记本平台独有的 **Code 43** 问题和 **虚拟化检测** 进行了优化配置。

## 核心特性

*   **解决 Code 43**: 通过注入自定义 **SSDT 电池补丁** (`ssdt1.aml`)，欺骗 NVIDIA 驱动认为系统拥有物理电池，从而通过移动端驱动的电源检查。
*   **伪装物理机 (Anti-Detection)**:
    *   伪装为 **ASUS ROG Strix** 主板 (SMBIOS Spoofing)。
    *   移除 KVM 签名 (`kvm=off`)。
    *   禁用 VirtIO 设备（使用 SATA 硬盘和 E1000 网卡），通过反虚拟化检测。
    *   禁用 QEMU Guest Agent、Balloon 和 Tablet 设备。
*   **高性能**: CPU 启用 `host` 模式及 `invtsc`，显卡直通。

## 硬件环境

*   **Model**: HP Omen 16 (13900HX)
*   **CPU**: Intel Core i9-13900HX (24 Cores / 32 Threads)
*   **GPU**: NVIDIA GeForce RTX 4060 Laptop GPU
*   **Host OS**: Proxmox VE 8.x
*   **Guest OS**: Windows 10 LTSC / Pro

## 必要文件准备

/usr/share/kvm/vbios_fixed.bin

/var/lib/libvirt/vbios/ssdt1.aml

## 虚拟机配置 (conf)

将以下配置覆盖或合并到你的 `/etc/pve/qemu-server/<VMID>.conf` 文件中。

> **注意**: 请根据你的实际路径修改 ISO 位置和 VBIOS 路径。

```bash
# ==========================================
# 核心 args 参数解释：
# 1. -cpu 重写: 强制关闭 kvm 签名，启用 invtsc (防止计时攻击)，设置 vendor_id 伪装。
# 2. 移除了 kvm_pv_unhalt/eoi: 这些是明显的半虚拟化特征，为了隐藏虚拟化必须移除。
# 3. -acpitable: 注入电池 SSDT，这是解决笔记本显卡 Code 43 的核心。
# 4. -global kvm-pit.lost_tick_policy=discard: 修正时钟策略。
# ==========================================
args: -cpu 'host,+vmx,+invtsc,kvm=off,hv_vendor_id=AsusTek,hv_spinlocks=0x1fff,hv_vapic,hv_time,hv_reset,hv_vpindex,hv_runtime,hv_synic,hv_stimer,-hypervisor' -acpitable file=/var/lib/libvirt/vbios/ssdt1.aml -global kvm-pit.lost_tick_policy=discard

bios: ovmf
boot: order=net0;sata0;ide0;ide2
cores: 16
# 启用 hidden=1 进一步隐藏 KVM CPUID 签名
cpu: host,hidden=1,flags=+vmx,+pcid,+ssse3,+sse4.1,+sse4.2,+aes,+xsave,+avx
efidisk0: local:100/vm-100-disk-0.raw,efitype=4m,pre-enrolled-keys=1,size=528K

# 显卡直通配置
# x-vga=1:以此为主显示输出
# romfile: 指定修补过的 VBIOS
hostpci0: 0000:01:00.0;0000:01:00.1,pcie=1,x-vga=1,romfile=vbios_fixed.bin

# 安装镜像
ide0: local:iso/win10.iso,media=cdrom,size=6821842K
# 驱动镜像 
ide2: local:iso/virtio.iso,media=cdrom,size=771138K

machine: pc-q35-9.2+pve1
memory: 12288
meta: creation-qemu=9.2.0,ctime=1765090900
name: win10-gpu

# [隐匿设置] 网络适配器
# 修改: virtio -> e1000 (Intel PRO/1000)
# 原因: VirtIO 网卡会被轻易检测到，使用模拟的 Intel 网卡更安全。
net0: e1000=BC:24:11:D3:42:E0,bridge=vmbr0,firewall=0

ostype: win10

# [隐藏设置] 硬盘控制器
# 修改: scsi0 (VirtIO SCSI) -> sata0
# 原因: 避免加载 VirtIO SCSI 驱动，减少虚拟化特征。开启 ssd=1 优化性能。
sata0: local:100/vm-100-disk-2.raw,discard=on,size=64G,ssd=1

# SMBIOS 伪装 (Base64 编码)
# 模拟为: ROG STRIX Z790-E GAMING WIFI
smbios1: uuid=63367c3d-d859-48c2-8bb2-6a642e8175d1,manufacturer=QVNVU1RlSyBDT01QVVRFUiBJTkMu,product=Uk9HIFNUUklYIFo3OTAtRSBHQU1JTkcgV0lGSQ==,version=UmV2IDEuMDE=,serial=UTA0QVhKWFZFSkZWMjI4,sku=RGVmYXVsdCBTdHJpbmc=,family=Uk9HIFNUUklY,base64=1

sockets: 1
unused0: local:100/vm-100-disk-1.raw

# USB 透传 (根据实际 lsusb 修改)
usb0: host=1532:00c5
usb1: host=41e4:2116

# [隐匿设置] 禁用 QEMU 辅助设备
# agent:0 禁用 QEMU Guest Agent
# balloon:0 禁用内存气球驱动
agent: 0
balloon: 0

# [隐匿设置] 禁用 USB 平板指针
# 平板指针是绝对定位设备，是虚拟机的典型特征，禁用后需在 USB 直通鼠标。
tablet: 0

vmgenid: 3a78e47e-00a0-4b17-8ceb-08d01b369a2c
```

## 关键技术细节

### 1. 为什么会有 Code 43？
笔记本独显（Mobile GPU）与台式机显卡不同，驱动程序（Driver）会通过 ACPI 读取电源管理状态。由于虚拟机通常不提供电池对象（Battery Object），NVIDIA 驱动会认为硬件状态异常从而报错 Code 43。
**解决方案**: 通过 `-acpitable file=.../ssdt1.aml` 向虚拟机注入一个虚假的电池设备，欺骗驱动程序。

### 2. 为什么不用 VirtIO？
虽然 VirtIO 性能更好，但它需要安装特殊的驱动程序（RedHat VirtIO），这会直接在设备管理器中检测为使用了虚拟机。
本项目为了通过部分软件的反虚拟机检测：
*   **磁盘**: 使用 `SATA` 模拟。
*   **网卡**: 使用 `e1000` (Intel Gigabit) 模拟。

### 3. VBIOS 处理
直接从系统 dump 的 BIOS 通常包含所有者的专有信息或头部垃圾数据。使用 `rom-parser` 检查并用 hex 编辑器切除头部是必须的步骤，否则虚拟机无法点亮屏幕。

## 已知限制

1.  **网速限制**: `e1000` 模拟网卡最大理论速度为 1Gbps，且 CPU 占用率略高于 VirtIO。
2.  **鼠标控制**: 由于禁用了 `tablet` 指针设备，你必须直通物理 USB 鼠标，否则 VNC/SPICE 控制台下的鼠标会不同步或无法使用。
3.  **显示输出**: 建议配置 **Looking Glass** 或使用 **Parsec** / **RDP** 进行远程连接以获得最佳体验。
请根据自己的显卡设备和usb设备的pci id来修改配置文件，类似0000:01:00.0 1532:00c5等
## 免责声明
本项目涉及硬件底层配置，操作不当可能导致数据丢失。请在操作前备份重要数据。作者不对任何硬件损坏负责。

---
*Created by wh210758*