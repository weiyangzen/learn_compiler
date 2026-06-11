## `sources/bpf-next/drivers/net/ethernet/renesas/rswitch_main.c`
- Purpose: main Renesas R-Switch-2 Ethernet switch driver. It owns switch-wide init/reset, per-port netdev creation, GWCA DMA queue management, ETHA/RMAC link setup, IRQ/NAPI handling, PHY/MDIO/SerDes plumbing, and PTP timestamp integration.
- Important symbols/configuration: `rswitch_reg_wait()`/`rswitch_modify()` are the low-level register helpers; `rswitch_init()` and `renesas_eth_sw_probe()` build the device; `rswitch_gwca_*` manages descriptor rings/IRQs; `rswitch_etha_*` manages MAC/MDIO/link mode; `rswitch_netdev_ops` exposes open/stop/xmit/hwtstamp hooks; SoC quirk table `rswitch_soc_no_speed_change` disables runtime speed changes on `r8a779f0 ES1.0`.
- Dependencies: relies on `rswitch.h`/`rswitch_l2.h` for register layout, queue/port macros, and L2 offload helpers; uses Linux DMA, NAPI, phylib, OF/MDIO, runtime PM, and `rcar_gen4_ptp_*` APIs for PHC support.
- Integration role: probe maps `"secure_base"`, allocates a shared `rswitch_private`, builds one `net_device` per possible port, initializes forwarding toward the GWCA CPU agent, registers IRQs, enables PTP, brings up ETHA/SerDes/PHY, then registers enabled ports as `tsn%d`.
- Risks: queue handling is complex and split across RX/TX/TS rings with explicit DMA barriers and link-fix descriptors, so descriptor state bugs are high-impact; halt path (`rswitch_gwca_halt()`) is the fallback for refill/format failures, meaning allocation pressure can take the whole switch offline; error unwinding is long and cross-cuts global/per-port state.
- Study notes: read in this order: `renesas_eth_sw_probe()` -> `rswitch_init()` -> `rswitch_device_alloc()` -> `rswitch_gwca_hw_init()` -> `rswitch_open()/rswitch_start_xmit()/rswitch_poll()` -> `rswitch_adjust_link()`.

## `sources/bpf-next/drivers/net/ethernet/renesas/rtsn.c`
- Purpose: single-netdev Renesas Ethernet-TSN driver for `renesas,r8a779g0-ethertsn`, covering DMA ring setup, mode transitions, MAC/PHY management, timestamping, and runtime datapath.
- Important symbols/configuration: `struct rtsn_private` is the whole device state; `rtsn_desc_alloc()`/`rtsn_chain_init()`/`rtsn_chain_format()` prepare BAT tables and TX/RX rings; `rtsn_hw_init()` drives RESET -> CONFIG -> OPERATION; `rtsn_open()/rtsn_stop()/rtsn_start_xmit()/rtsn_poll()` are the netdev datapath; `rtsn_mdio_alloc()` temporarily forces CONFIG mode to register MDIO access.
- Dependencies: uses `rtsn.h` for register and descriptor ABI, `rcar_gen4_ptp.h` for PHC/timestamps, plus Linux DMA, phylib, OF MDIO, reset controller, NAPI, and runtime PM.
- Integration role: probe maps `"tsnes"` and `"gptp"` resources, allocates/registers one Ethernet device, registers PHC and MDIO, then open-time init allocates rings, resets/configures hardware, connects PHY, and requests separate TX/RX IRQs.
- Risks: TX path only accepts frames fitting a single descriptor (`skb->len < TX_DS`), unlike `rswitch`; timestamp TX completion uses current PHC time in `rtsn_tx_free()` rather than a hardware-returned per-packet timestamp; RX refill stops on allocation failure and leaves progress for later NAPI runs.
- Study notes: the mode-machine helpers (`rtsn_read_mode()`, `rtsn_wait_mode()`, `rtsn_change_mode()`) are central because link changes and MDIO registration both rely on explicit DISABLE/CONFIG transitions.

## `sources/bpf-next/drivers/net/ethernet/renesas/rtsn.h`
- Purpose: hardware ABI header for the RTSN driver. It defines register offsets, bitfields, descriptor formats, ring sizing constants, and mode enums.
- Important symbols/configuration: `enum rtsn_reg` partitions AXIBMI / TSNMHD / RMSO / RMRO regions; `RTSN_INTERVAL_US` and `RTSN_TIMEOUT_US` define polling timing; `TX_CHAIN_SIZE`/`RX_CHAIN_SIZE` set 1024-entry default rings; `struct rtsn_desc`, `rtsn_ext_desc`, and `rtsn_ext_ts_desc` are packed DMA-visible layouts; `enum DIE_DT` defines descriptor ownership/state encoding.
- Dependencies: consumed directly by `rtsn.c`; assumes Linux endian types and kernel bit helpers.
- Integration role: this file is the contract between software and hardware. Ring formatting, IRQ programming, and timestamp extraction in `rtsn.c` all depend on these exact field encodings.
- Risks: descriptors use 32-bit `dptr` fields, matching the driver’s forced 32-bit DMA mask; any future wider-DMA hardware variant would need ABI changes. Several macros encode raw bit shifts/masks, so misuse is easy.
- Study notes: start with `enum DIE_DT`, then `struct rtsn_*desc`, then register groups around `OCR/OSR`, `TDIS0/RDIS0`, `MPSM/MPIC/MLVC`.

## `sources/bpf-next/drivers/net/ethernet/renesas/sh_eth.c`
- Purpose: legacy SuperH/R-Car Ethernet driver supporting many Renesas/SuperH MAC variants behind a shared netdev implementation, with per-SoC capability tables and optional TSU support.
- Important symbols/configuration: large `sh_eth_cpu_data` tables describe reset methods, register layouts, interrupt masks, and feature bits per SoC; `sh_eth_ring_init()/sh_eth_ring_format()` build classic RX/TX descriptor rings; `sh_eth_dev_init()/sh_eth_dev_exit()` program the MAC/DMA; `sh_eth_interrupt()` + `sh_eth_poll()` implement IRQ/NAPI; `sh_eth_tsu_*` manages multicast/VLAN filtering via TSU CAM.
- Dependencies: depends heavily on `sh_eth.h` for register indices, descriptor/status bits, CPU capability flags, and private-state layout; uses Linux MDIO bitbang, phylib, runtime PM, ethtool, VLAN, OF MDIO, DMA, and NAPI.
- Integration role: `sh_eth_drv_probe()` chooses the SoC profile from platform ID or DT compatible, maps the main and optional TSU resource, creates an MDIO bus, registers the netdev, and exposes optional TSU-backed multicast/VLAN filtering and WoL.
- Risks: one driver body serves multiple incompatible register maps, so capability flags are correctness-critical; reset/open/close paths must preserve variant-specific state such as TSU, RMII select, and MAC registers; RX path contains variant-specific descriptor-status interpretation (`csmr` right-shift quirk).
- Study notes: understand the architecture through `sh_eth_cpu_data`, then read `sh_eth_drv_probe()`, `sh_eth_open()`, `sh_eth_dev_init()`, `sh_eth_interrupt()/sh_eth_poll()`, and only then the TSU helper block.

## `sources/bpf-next/drivers/net/ethernet/renesas/sh_eth.h`
- Purpose: shared ABI/config header for `sh_eth.c`, covering register numbering, bit definitions, descriptor formats, SoC capability descriptors, and driver-private state.
- Important symbols/configuration: register enum values are abstract indices, later mapped to physical offsets by per-SoC arrays; `struct sh_eth_txdesc`/`sh_eth_rxdesc` define DMA ring format; `struct sh_eth_cpu_data` is the variant capability table contract; `struct sh_eth_private` stores runtime ring, PHY, TSU, PM, and feature state.
- Dependencies: used by `sh_eth.c`; depends on kernel types and compile-time config for `SH_ETH_RX_ALIGN`.
- Integration role: enables a single source file to support gigabit, fast Ethernet, TSU, dual-port, and WoL-capable variants by switching on `register_type` plus feature bits.
- Risks: ethtool register dump stability depends on the register enum order not changing except append-only; packed/aligned descriptor structs are hardware-facing ABI and must stay exact; many feature flags are negative (`no_*`) and easy to misuse.
- Study notes: the most important abstractions are `struct sh_eth_cpu_data` and the TX/RX descriptor status bits (`TD_*`, `RD_*`), since the core driver logic branches on them everywhere.

## `sources/bpf-next/drivers/net/ethernet/rocker/Kconfig`
- Purpose: Kconfig entry for the Rocker switch driver family.
- Important symbols/configuration: `NET_VENDOR_ROCKER` is the vendor menu gate; `ROCKER` is the actual tristate driver option, depending on `PCI && NET_SWITCHDEV && BRIDGE` and selecting `CRC32`.
- Dependencies: build-time integration with PCI, switchdev, and bridge subsystems.
- Integration role: exposes the driver as module `rocker` and ensures it is only offered when switchdev-style bridge offload infrastructure is available.
- Risks: marked `EXPERIMENTAL`; no runtime details here, but the dependency set shows it is tightly coupled to Linux bridge/switchdev infrastructure.
- Study notes: this file is small but tells you the driver is PCI-based, switch-oriented, and not a plain Ethernet NIC.

## `sources/bpf-next/drivers/net/ethernet/rocker/Makefile`
- Purpose: build recipe for the Rocker driver objects.
- Important symbols/configuration: `obj-$(CONFIG_ROCKER) += rocker.o`; composite object `rocker-y := rocker_main.o rocker_tlv.o rocker_ofdpa.o`.
- Dependencies: build depends on three translation units, implying clear separation between main PCI/device logic, TLV encoding/decoding, and OF-DPA world implementation.
- Integration role: selecting `CONFIG_ROCKER` links all three pieces into one module.
- Risks: none in isolation, but it signals that `rocker.h`/`rocker_hw.h` are shared interfaces across multiple C files.
- Study notes: use this to prioritize reading order: main logic, then TLV helpers, then OF-DPA behavior.

## `sources/bpf-next/drivers/net/ethernet/rocker/rocker.h`
- Purpose: internal driver interface for Rocker core and “world” backends.
- Important symbols/configuration: `struct rocker_desc_info` and `struct rocker_dma_ring_info` wrap DMA descriptor/ring state; `struct rocker_port` models each exposed netdev and its TX/RX NAPI rings; `struct rocker` is the device-global state including PCI mapping, MSI-X vectors, cmd/event rings, FIB notifier, workqueue, and backend private storage; `struct rocker_world_ops` is the plug-in API for backend behavior.
- Dependencies: includes `rocker_hw.h` for hardware ABI, plus Linux notifier, neighbour, switchdev, netdevice, and kernel types.
- Integration role: this is the main software architecture boundary. Core code can manage hardware/rings while backend implementations such as `rocker_ofdpa_ops` supply port semantics, FDB/VLAN operations, bridge integration, and FIB reactions.
- Risks: the `world_ops` surface is large and stateful, so backend/core contract mismatches can break bridge or routing offload behavior; multiple layers own private pointers (`wpriv`, `port->wpriv`), making lifetime discipline important.
- Study notes: read `struct rocker_world_ops` as the feature map of the driver: STP, bridge flags, ageing, VLAN/FDB, master linking, neighbour handling, MAC/VLAN learning events, and IPv4 FIB offload hooks.

## `sources/bpf-next/drivers/net/ethernet/rocker/rocker_hw.h`
- Purpose: hardware/TLV ABI definition for the Rocker switch ASIC emulator/device.
- Important symbols/configuration: defines return codes, PCI IDs, BAR size, MSI-X vector layout, DMA ring register layout, ring sizes, `struct rocker_desc`, `struct rocker_tlv`, command/event/RX/TX TLV namespaces, OF-DPA table/group encodings, and control/status register offsets.
- Dependencies: consumed by Rocker source files and by `rocker.h`; depends on kernel types and byte-order helpers used by macros such as `ROCKER_GROUP_*`.
- Integration role: this file is the authoritative protocol between host driver and hardware/firmware: command submission, event parsing, RX/TX offload metadata, and OF-DPA object encoding all flow through these enums and structs.
- Risks: it is effectively a UAPI-like internal ABI, so field/macro changes have cross-file impact; group ID macros are dense bit encodings and a visible typo risk exists (`ROCKER_GROUP_VLAN_GET` references `ROCKER_GROUP_VLAN_ID_MASK`/`SHIFT`, while the defined macros use `ROCKER_GROUP_VLAN_MASK`/`SHIFT`).
- Study notes: useful reading order is `struct rocker_desc` -> DMA ring registers -> command/event TLVs -> RX/TX TLVs -> OF-DPA tables/groups -> top-level control registers.
