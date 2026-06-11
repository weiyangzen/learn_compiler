## `sources/bpf-next/drivers/net/ethernet/dlink/dl2k.c`
- Purpose: PCI Ethernet driver implementation for D-Link DL2000/IP1000A-class gigabit adapters. It owns probe/remove, netdev lifecycle, descriptor-ring DMA, interrupt handling, PHY/MII bit-banged management, EEPROM parsing, multicast filtering, ethtool, and suspend/resume.
- Important symbols/config:
  - Module params: `mtu[]`, `vlan[]`, `jumbo[]`, `media[]`, `tx_flow`, `rx_flow`, `copy_thresh`, `rx_coalesce`, `rx_timeout`, `tx_coalesce`.
  - Core entry points: `rio_probe1()`, `rio_open()`, `rio_close()`, `rio_interrupt()`, `start_xmit()`, `receive_packet()`, `rio_error()`.
  - Netdev/ethtool integration: `netdev_ops`, `ethtool_ops`.
  - Hardware helpers: `dw*/dr*` MMIO accessors, `mii_*` bit-banged PHY ops, `parse_eeprom()`, `rio_hw_init()`.
- Dependencies: relies on `dl2k.h` register/bit definitions and `struct netdev_private`; Linux PCI, DMA API, net_device, skbuff, ethtool, timer, and PM APIs.
- Integration role: binds devices from `rio_pci_tbl`, allocates coherent TX/RX rings, configures MAC/PHY state, exposes MII ioctl/ethtool controls, and manages link/carrier state through interrupt and timer paths.
- Risks:
  - `rio_probe1()` ignores `parse_eeprom()` failure; probe continues even after CRC/cell parse errors, so partially initialized identity/config is possible.
  - `start_xmit()` does not check `dma_mapping_error()` for TX mappings.
  - Ring index handling mixes modulo arithmetic and difference calculations; correctness depends on bounded queue usage and deserves careful tracing.
  - RX refill/timer recovery rewrites descriptor `fraginfo` after allocation failures; recovery is best-effort and can leave holes.
  - Some PHY programming is undocumented “magic” for specific revisions, making hardware behavior hard to reason about.
- Study notes: focus on the ownership model of `cur_*`/`old_*`, the `TFDDone`/`RFDDone` conventions, and how `mii_set_media[_pcs]()` differs for copper vs fiber. The driver still uses legacy `net_device_stats` and software MII bit-banging rather than phylib.

## `sources/bpf-next/drivers/net/ethernet/dlink/dl2k.h`
- Purpose: shared hardware/driver definitions for `dl2k.c`.
- Important symbols/config:
  - Ring sizing and MTU constants: `TX_RING_SIZE`, `RX_RING_SIZE`, `PACKET_SIZE`, `MAX_JUMBO`, `TX_TIMEOUT`.
  - Register map enums: `dl2x_offsets`.
  - Bitfields: `IntStatus_bits`, `ReceiveMode_bits`, `MACCtrl_bits`, `TFC_bits`, `RFS_bits`, reset and LED bits.
  - EEPROM layout: `SROM_t`.
  - Descriptor and private state: `struct netdev_desc`, `struct netdev_private`.
  - PCI IDs: `rio_pci_tbl`, `CHIP_IP1000A`.
- Dependencies: Linux core headers plus PCI/net/MII/ethtool/DMA-adjacent types; exports `MODULE_DEVICE_TABLE`.
- Integration role: defines the ABI between the driver and hardware registers/descriptors, plus all per-device software state used across probe/open/IRQ/PM paths.
- Risks:
  - `struct netdev_desc` encodes DMA address and length into `fraginfo`; callers must preserve upper/lower bit semantics exactly.
  - Large `struct netdev_private` contains many mutable fields touched from timer, IRQ, and TX contexts, so lock discipline matters.
  - `mcast_filter[4]` exists in private state but the visible driver mostly computes multicast tables on stack, so this field may be vestigial.
- Study notes: understand the split between low-word vs high-word MAC/ASIC control bits and the use of 48-bit DMA address extraction via `DMA_BIT_MASK(48)`.

## `sources/bpf-next/drivers/net/ethernet/dlink/sundance.c`
- Purpose: full PCI Ethernet driver for Sundance ST201/Alta and related fast Ethernet adapters; appears to be an older sibling/reference design for `dl2k`.
- Important symbols/config:
  - Module params: `debug`, `rx_copybreak`, `media[]`, `flowctrl`.
  - Fixed ring sizes: `TX_RING_SIZE 32`, `RX_RING_SIZE 64`, `RX_BUDGET 32`.
  - Device tables: `sundance_pci_tbl`, `pci_id_tbl`.
  - Core paths: `sundance_probe1()`, `netdev_open()`, `start_tx()`, `intr_handler()`, `rx_poll()`, `tx_poll()`, `netdev_close()`.
  - MII/EEPROM helpers: `eeprom_read()`, `mdio_read()`, `mdio_write()`, `mdio_wait_link()`.
  - Queue/tasklet state lives in `struct netdev_private`.
- Dependencies: Linux PCI, DMA, netdev, skbuff, tasklet, timer, ethtool, MII helper APIs. Uses direct register definitions local to this file rather than a separate header.
- Integration role: binds specific Sundance/D-Link/IC+ PCI IDs, allocates DMA rings, exposes generic MII ioctl/ethtool support, and manages RX/TX with tasklets instead of fully inline interrupt processing.
- Risks:
  - Heavy reliance on tasklets and legacy MII helpers marks old driver architecture; modernization expectations differ from newer NAPI/phylib drivers.
  - TX reclaim uses hardware frame-id heuristics and revision-specific branches; this is correctness-sensitive and hardware-specific.
  - Probe registers the netdev before PHY discovery/config override completes, then unregisters on failure; valid but slightly awkward lifecycle.
  - Uses many ad hoc magic values in reset/flow-control/debug paths.
- Study notes: compare this file to `dl2k.c` to see lineage. Key conceptual differences are 32-bit descriptors, tasklet-based deferred RX/TX processing, and stronger use of `mii_if_info`/generic MII helpers.

## `sources/bpf-next/drivers/net/ethernet/ec_bhf.c`
- Purpose: PCI network driver for Beckhoff CX50xx EtherCAT master hardware on CCAT FPGA, using DMA-backed descriptor FIFOs and high-resolution timer polling rather than IRQ-driven RX/TX.
- Important symbols/config:
  - Polling interval: `TIMER_INTERVAL_NSEC`, module param `polling_frequency`.
  - Block-discovery offsets: `INFO_BLOCK_*`, `EC_*_OFFSET`, `DMA_CHAN_*`.
  - Descriptor layouts: `struct rx_header`, `struct rx_desc`, `struct tx_header`, `struct tx_desc`.
  - Per-device state: `struct ec_bhf_priv`, `struct bhf_dma`.
  - Core paths: `ec_bhf_probe()`, `ec_bhf_open()`, `ec_bhf_stop()`, `ec_bhf_start_xmit()`, `ec_bhf_process_rx()`, `ec_bhf_process_tx()`.
- Dependencies: Linux PCI, coherent DMA allocation, netdev/skbuff APIs, hrtimer, MMIO I/O. No visible phylib/ethtool support.
- Integration role: discovers the EtherCAT function through CCAT info blocks, maps BAR0/BAR2, allocates aligned DMA windows per DMA channel, feeds RX descriptors into hardware FIFOs, and polls completion state with an hrtimer.
- Risks:
  - No interrupt path; performance and latency are bound to the polling timer, and CPU cost depends on `polling_frequency`.
  - TX completion handling only wakes the queue when the next descriptor’s `sent` bit flips; queue/backpressure logic is minimal.
  - RX allocates a fresh skb and copies payload on every packet; no zero-copy or NAPI batching.
  - `ec_bhf_start_xmit()` assumes payload fits `PKT_PAYLOAD_SIZE`; visible code does not enforce MTU bounds explicitly here.
- Study notes: the critical logic is the DMA window alignment in `ec_bhf_alloc_dma_mem()` and the ring-like descriptor cycling implemented entirely in shared DMA memory plus FIFO MMIO doorbells.

## `sources/bpf-next/drivers/net/ethernet/emulex/Kconfig`
- Purpose: top-level Kconfig menu for Emulex Ethernet drivers.
- Important symbols/config:
  - `NET_VENDOR_EMULEX`: vendor gate, `bool`, default `y`, depends on `PCI`.
  - Includes `drivers/net/ethernet/emulex/benet/Kconfig` when enabled.
- Dependencies: Kconfig only; no code symbols.
- Integration role: exposes the Emulex submenu in kernel configuration and acts as the parent guard for benet options.
- Risks: none in code terms; main impact is build visibility.
- Study notes: this file is purely configuration plumbing. Actual driver selection happens in the sourced benet Kconfig.

## `sources/bpf-next/drivers/net/ethernet/emulex/Makefile`
- Purpose: top-level build rule for Emulex Ethernet drivers.
- Important symbols/config:
  - `obj-$(CONFIG_BE2NET) += benet/`
- Dependencies: kernel kbuild; tied directly to `CONFIG_BE2NET`.
- Integration role: enters the `benet/` subdirectory only when the be2net driver is selected.
- Risks: none beyond standard kbuild gating.
- Study notes: confirms there is only one visible Emulex Ethernet subdriver in this subset.

## `sources/bpf-next/drivers/net/ethernet/emulex/benet/Kconfig`
- Purpose: Kconfig options for the Emulex/ServerEngines BladeEngine `be2net` driver family.
- Important symbols/config:
  - `BE2NET`: main tristate driver option, depends on `PCI`.
  - `BE2NET_HWMON`: optional hwmon exposure, depends on `BE2NET && HWMON`, default `y`.
  - Chip-family gates: `BE2NET_BE2`, `BE2NET_BE3`, `BE2NET_LANCER`, `BE2NET_SKYHAWK`, all default `y`.
  - Warning comment when all family options are disabled.
- Dependencies: Kconfig relationships only.
- Integration role: lets one source tree target multiple ASIC families while compiling out unsupported paths via preprocessor guards in headers/code.
- Risks:
  - Disabling all family booleans while keeping `BE2NET` enabled leaves a nominally built but intentionally useless configuration, called out by the warning comment.
  - `BE2NET_HWMON` has a careful built-in/module dependency to avoid invalid `y/m` combinations.
- Study notes: these booleans directly control macros in `be.h` such as `lancer_chip()`, `skyhawk_chip()`, `BE3_chip()`, and `BE2_chip()`.

## `sources/bpf-next/drivers/net/ethernet/emulex/benet/Makefile`
- Purpose: build composition for the `be2net` driver.
- Important symbols/config:
  - `obj-$(CONFIG_BE2NET) += be2net.o`
  - `be2net-y := be_main.o be_cmds.o be_ethtool.o be_roce.o`
- Dependencies: kbuild; source files listed are not included in the prompt.
- Integration role: links the benet driver from four translation units, indicating a split across main datapath, firmware/command handling, ethtool, and RoCE support.
- Risks: none visible here; the main note is that `be.h` is shared across multiple C files.
- Study notes: `be_roce.o` being unconditional inside `be2net-y` suggests runtime/compile-time feature guards are handled inside the sources rather than Makefile selection.

## `sources/bpf-next/drivers/net/ethernet/emulex/benet/be.h`
- Purpose: central internal header for the `be2net` driver family, defining device IDs, limits, queue abstractions, stats/state structures, feature flags, helper macros, and exported internal prototypes.
- Important symbols/config:
  - Identity/constants: `DRV_NAME`, vendor/device IDs, MTU/GSO limits, queue lengths, max queue/vector counts, RSS table sizes.
  - Core abstractions: `struct be_dma_mem`, `struct be_queue_info`, `struct be_eq_obj`, `struct be_tx_obj`, `struct be_rx_obj`, `struct be_adapter`.
  - Statistics/state: `struct be_tx_stats`, `struct be_rx_stats`, `struct be_drv_stats`, `struct be_error_recovery`, `struct rss_info`, `struct phy_info`.
  - Ring helpers: `MODULO()`, `index_adv()`, `queue_head_node()`, `queue_tail_node()`, `queue_*_inc()`.
  - Feature encoding: `BE_WRB_F_*` macros and `struct be_wrb_params`.
  - Family selection macros: `lancer_chip()`, `skyhawk_chip()`, `BE3_chip()`, `BE2_chip()`, `BEx_chip()`.
  - Error-state helpers: `be_check_error()`, `be_set_error()`, `be_clear_error()`.
- Dependencies: Linux PCI/net headers, hwmon, workqueues, firmware, cpumasks, VLAN/IP/TCP/IPv6 headers, and local headers `be_hw.h` and `be_roce.h`.
- Integration role: acts as the shared ABI among `be_main.c`, `be_cmds.c`, `be_ethtool.c`, and `be_roce.c`. It encodes queue geometry, hardware-family capability gates, and the driver-wide adapter object used across control/data paths.
- Risks:
  - `struct be_adapter` is very large and highly stateful; concurrency boundaries are spread across mutexes, spinlocks, delayed work, NAPI, and MSI-X objects.
  - Many limits are compile-time fixed (`MAX_*`, `*_Q_LEN`), so array-backed objects depend on careful bounds negotiation with firmware/resources.
  - Feature/chip macros depend on Kconfig booleans; mismatched assumptions across translation units would be subtle.
  - `MODULO()` requires power-of-two limits and enforces this with `BUG_ON`; misuse is fatal.
- Study notes: start with `struct be_adapter`, then follow queue-related structs. The visible header shows a mature multi-ASIC driver architecture: firmware mailbox, MSI-X/NAPI scaling, SR-IOV/VFs, RoCE integration, hwmon, RSS, VXLAN offloads, and structured error recovery.
