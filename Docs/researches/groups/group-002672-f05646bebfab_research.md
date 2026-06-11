## `sources/bpf-next/drivers/net/ethernet/tundra/tsi108_eth.h`
- Purpose: register map and DMA descriptor ABI for the Tsi108 GigE controller; this is a pure hardware-definition header consumed by the actual driver.
- Important symbols: `TSI_WRITE/READ` and `TSI_WRITE_PHY/READ_PHY` wrap big-endian MMIO access; the file defines register offsets, bitfields for MAC/EC/statistics/interrupt blocks, and queue control fields for TX/RX engines.
- Descriptor ABI: `tx_desc` and `rx_desc` are explicitly `aligned(32)` and annotated as assuming big-endian byte order; ownership, SOF/EOF, checksum/padding/VLAN, and error bits live in `misc`/status fields.
- Dependencies/integration: only includes `<linux/types.h>` but assumes surrounding code provides `data->regs`, `data->phyregs`, `out_be32`, and `in_be32`; consumer code must honor the register layout exactly.
- Risks/study notes: endianness is the central hazard here; using little-endian descriptor writes or wrong alignment would break DMA. Statistics counters expose per-register carry bits and separate carry summary registers, so readers likely need rollover handling rather than naïve reads.

## `sources/bpf-next/drivers/net/ethernet/vertexcom/Kconfig`
- Purpose: Kconfig entrypoint for Vertexcom Ethernet drivers.
- Important symbols: `NET_VENDOR_VERTEXCOM` is the vendor menu gate; `MSE102X` builds the SPI-attached Vertexcom MSE102x network driver as `y/m/n`.
- Dependencies: `MSE102X` depends only on `SPI`, reflecting that the visible implementation is an SPI netdev rather than PCI/platform Ethernet.
- Integration role: this file controls whether `drivers/net/ethernet/vertexcom/Makefile` emits `mse102x.o`.
- Risks/study notes: no additional feature selects are declared, so all networking functionality must come from generic netdev/SPI core support already present elsewhere.

## `sources/bpf-next/drivers/net/ethernet/vertexcom/Makefile`
- Purpose: build wiring for the Vertexcom subtree.
- Important symbols: `obj-$(CONFIG_MSE102X) += mse102x.o`.
- Dependencies/integration: directly ties the `MSE102X` Kconfig symbol to compilation of the single driver source.
- Study notes: there are no helper objects or shared library pieces here; all runtime behavior for this vendor subtree is concentrated in `mse102x.c`.

## `sources/bpf-next/drivers/net/ethernet/vertexcom/mse102x.c`
- Purpose: SPI Ethernet driver for Vertexcom MSE1021/MSE1022 chips, implementing a framed SPI transport with a command/response handshake around Ethernet packets.
- Important symbols/configuration: protocol markers `DET_CMD`, `DET_SOF`, `DET_DFT`; command encoding via `CMD_RTS`/`CMD_CTR`, `CMD_MASK`, `LEN_MASK`; SPI speed bounds `MIN_FREQ_HZ`/`MAX_FREQ_HZ`; software queue cap `TX_QUEUE_MAX`.
- Core structures: `mse102x_net` holds netdev-facing state, TX skb queue, and custom stats; `mse102x_net_spi` adds SPI transport state, a mutex for serialized frame exchange, workqueue TX path, and optional debugfs state.
- Runtime flow: TX is asynchronous through `tx_work`, which repeatedly negotiates `CMD_RTS`/`CMD_CTR` before sending a frame wrapped with SOF/footer; RX runs in the threaded IRQ, polls a command response for frame length, then reads an SOF+payload+footer SPI frame and injects it with `netif_rx`.
- Dependencies/integration: uses SPI core, OF MAC-address helpers (`of_get_ethdev_address`), ethtool stats, debugfs, threaded IRQs, and standard netdev ops. Device matching is both DT (`vertexcom,mse1021`/`mse1022`) and SPI-ID based.
- Risks: TX and RX both serialize on one mutex and one reusable `spi_transfer`, so throughput is intentionally single-lane; RX assumes one interrupt per incoming packet; invalid command/length responses still require consuming a maximal-sized frame, which is protocol-correct but expensive. Driver stats are private and separate from `ndev->stats`, so debugging needs both views.
- Study notes: no PHY management or link negotiation is visible; `netif_carrier_on()` is forced at open time, so link semantics appear transport-driven rather than PHY-driven.

## `sources/bpf-next/drivers/net/ethernet/via/Kconfig`
- Purpose: Kconfig for VIA Ethernet drivers.
- Important symbols: `VIA_RHINE`, optional `VIA_RHINE_MMIO`, and `VIA_VELOCITY`.
- Dependencies: Rhine depends on PCI or vt8500-style platform support, I/O ports, DMA, and selects `CRC32`/`MII`; Velocity depends on PCI or OF-address/IRQ platform support, DMA, and selects `CRC32`, `CRC_CCITT`, and `MII`.
- Integration role: `VIA_RHINE_MMIO` is a build-time behavioral switch, not a separate driver; it changes whether Rhine prefers MMIO over PIO.
- Risks/study notes: both drivers still carry platform-bus support paths, so portability is broader than typical PCI-only NIC drivers; the Kconfig split implies two substantially different hardware families under one vendor menu.

## `sources/bpf-next/drivers/net/ethernet/via/Makefile`
- Purpose: build wiring for VIA drivers.
- Important symbols: `via-rhine.o` under `CONFIG_VIA_RHINE`, `via-velocity.o` under `CONFIG_VIA_VELOCITY`.
- Integration role: one object per driver; no shared VIA support library is used in this subset.
- Study notes: build structure mirrors the Kconfig split between Fast Ethernet Rhine and Gigabit Velocity.

## `sources/bpf-next/drivers/net/ethernet/via/via-rhine.c`
- Purpose: full netdev driver for VIA Rhine family Fast Ethernet controllers, supporting PCI and vt8500-style platform devices with NAPI, MII management, VLAN filtering on newer parts, WOL, and power management.
- Important symbols/configuration: module params `debug`, `rx_copybreak`, `avoid_D3`; ring sizes `TX_RING_SIZE=64`, `RX_RING_SIZE=64`; quirk flags (`rqWOL`, `rqRhineI`, `rqMgmt`, `rqNeedEnMMIO`, etc.) drive most chip-family branching.
- Core data model: `rhine_private` owns DMA descriptor rings, skb arrays, optional Rhine-I bounce buffers, MII state, NAPI, work items for reset/slow events, VLAN bitmap, and WOL settings. Descriptor formats are simple 4-word RX/TX DMA entries with `DescOwn` ownership and optional VLAN tag flagging.
- Runtime flow: probe resolves PCI or platform resources, establishes quirks from revision/OF data, initializes power/MMIO/MAC state, and registers a netdev. `rhine_open` allocates coherent rings and RX buffers, resets hardware, enables NAPI and interrupts. IRQ only disables interrupts and schedules NAPI; `rhine_napipoll` performs RX, TX completion, stats overflow handling, and slow-event deferral.
- Dependencies/integration: heavy use of PCI, OF/platform, DMA API, MII helpers, ethtool, NAPI, workqueues, DMI, and PM. `CONFIG_VIA_RHINE_MMIO` affects how PCI BARs are used and verified against PIO.
- Risks: mixed PIO/MMIO support and posted-write handling (`IOSYNC`) are central correctness points; Rhine-I needs alignment/bounce-buffer special handling. Error recovery is workqueue-based and can rebuild rings in place. RX stats come partly from device counters that require awkward clear semantics, so concurrent reads need care.
- Study notes: the source contains a long embedded “Theory of Operation” that is still accurate to the visible implementation: fixed-size rings, optional RX copybreak, alignment-driven copies, and split control between TX path and IRQ/NAPI path.

## `sources/bpf-next/drivers/net/ethernet/via/via-velocity.c`
- Purpose: netdev driver for VIA Velocity gigabit controllers, supporting PCI and platform instantiation, multi-queue TX descriptor hardware, checksum/VLAN offload, CAM-based multicast/VLAN filtering, interrupt coalescing, WOL, and PM suspend/resume.
- Important symbols/configuration: large module-param surface via `VELOCITY_PARAM` arrays (`RxDescriptors`, `TxDescriptors`, `rx_thresh`, `DMA_length`, `IP_byte_align`, `flow_control`, `speed_duplex`, `wol_opts`) plus scalar `rx_copybreak`; chip table currently exposes `CHIP_TYPE_VT6110`.
- Core data model: `velocity_info` in the header carries MAC register mapping, option state, RX/TX ring pools, per-queue transmit bookkeeping, MIB counters, VLAN bitmaps, WOL state, PM context, and NAPI. This C file programs those abstractions through `via-velocity.h` register/descriptor helpers.
- Runtime flow: probe allocates a netdev, resolves PCI or OF resources, maps BAR/register space, reads MAC/PHY state, parses per-instance module options, and registers the netdev. `velocity_open` allocates DMA rings lazily, powers the chip to D0, cold-initializes registers, requests IRQ, hands RX descriptors to hardware, and enables NAPI/interrupts. IRQ acks ISR, schedules NAPI, and defers RX/TX service plus error handling. TX maps skb head/frags into one descriptor with up to 7 segments; RX may copy tiny packets or recycle the full DMA skb.
- Dependencies/integration: depends on the companion header for nearly all register definitions/macros and on MII, ethtool, NAPI, CRC helpers, OF/platform, PCI PM, inet notifier support for ARP-based WOL, and DMA APIs.
- Risks: the driver mixes old-style `net_device_stats` with hardware MIB accounting; TX and RX ring management is custom and multi-queue-aware but only queue 0 is used in the visible TX path. WOL/PM logic is elaborate and context-save based, which is a classic area for regressions. Some code still reflects out-of-tree heritage and hardware-specific magic constants.
- Study notes: interrupt moderation is programmable via ethtool coalesce hooks and encoded timer fields; MTU changes are handled by building fresh rings in a temporary `velocity_info` and swapping RX/TX state under locks.

## `sources/bpf-next/drivers/net/ethernet/via/via-velocity.h`
- Purpose: hardware ABI header for the VIA Velocity driver, defining register layout, bitfields, descriptor formats, option enums, driver-private structures, and many register/MII helper macros.
- Important symbols: `struct mac_regs` overlays the 256-byte device register block; `struct rx_desc`/`struct tx_desc` define the DMA descriptor ABI; `struct velocity_info` is the driver’s private state contract shared with `via-velocity.c`.
- Dependencies/integration: the header assumes Linux networking, VLAN, skb, DMA, and MII types/macros are already available in the including translation unit. It also exposes inline helpers such as `velocity_get_ip`, `velocity_update_hw_mibs`, and `init_flow_control_register`.
- Risks: many helper macros perform read-modify-write MMIO or MDIO operations with side effects; consumers must understand ordering and serialization. Descriptor ownership uses little-endian encoded fields (`cpu_to_le16`), unlike the Tsi108 header’s big-endian model.
- Study notes: this file is effectively the hardware programming manual encoded as C. When reading `via-velocity.c`, most “magic” register writes resolve here, especially CAM, WOL, MII, ISR/IMR, queue control, and PHY-ID handling.

## `sources/bpf-next/drivers/net/ethernet/wangxun/Kconfig`
- Purpose: Kconfig menu for Wangxun Ethernet drivers and their shared library.
- Important symbols: internal/common `LIBWX`; physical-function drivers `NGBE` and `TXGBE`; virtual-function drivers `TXGBEVF` and `NGBEVF`.
- Dependencies/selects: `LIBWX` depends on `PTP_1588_CLOCK_OPTIONAL` and selects `PAGE_POOL`, `DIMLIB`, `PHYLINK`; `TXGBE` adds substantial infra requirements (`COMMON_CLK`, `I2C_DESIGNWARE_PLATFORM`, `REGMAP`, `SFP`, GPIO, `PCS_XPCS`, optional `HWMON` built-in); VF drivers require PCI MSI/MSI-X style support and reuse `LIBWX`.
- Integration role: establishes that Wangxun drivers are organized around a reusable common library rather than standalone per-driver implementations.
- Study notes: help text points to documentation files and distinguishes PF vs VF products; the visible build files do not show source internals, only composition.

## `sources/bpf-next/drivers/net/ethernet/wangxun/Makefile`
- Purpose: top-level build wiring for Wangxun Ethernet drivers.
- Important symbols: `obj-$(CONFIG_LIBWX) += libwx/`, plus per-driver subdirectories `txgbe/`, `txgbevf/`, `ngbe/`, `ngbevf/`.
- Integration role: confirms the subtree is modularized around a common helper library and separate PF/VF device families.
- Study notes: nothing here implies object sharing between PF/VF beyond `libwx`; the actual driver composition is delegated to subdirectory makefiles.

## `sources/bpf-next/drivers/net/ethernet/wangxun/libwx/Makefile`
- Purpose: build composition for the shared Wangxun support library object `libwx.o`.
- Important symbols: `libwx-objs := wx_hw.o wx_lib.o wx_ethtool.o wx_ptp.o wx_mbx.o wx_sriov.o wx_vf.o wx_vf_lib.o wx_vf_common.o`.
- Dependencies/integration: the single built object aggregates hardware access, generic library logic, ethtool, PTP, mailbox/SR-IOV, and VF common/support layers; all Wangxun drivers selecting `LIBWX` link against this bundle.
- Risks/study notes: because PF and VF support live in the same common object list, ABI and dependency boundaries likely sit at source-file level rather than separate link units. The visible makefile suggests `libwx` is substantial and central to all Wangxun drivers in this subtree.
