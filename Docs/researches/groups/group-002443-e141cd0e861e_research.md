## `sources/bpf-next/drivers/net/ethernet/davicom/dm9000.c`
- Purpose: platform-driver-based Linux netdev driver for Davicom DM9000 parallel-bus Fast Ethernet chips (`TYPE_DM9000E/A/B`), covering probe/remove, netdev ops, ethtool, EEPROM/PHY access, RX/TX, WoL, and PM suspend/resume.
- Important symbols/configuration: `struct board_info` is the central state container; module params `watchdog` and `debug`; function-pointer I/O backend selection via `dm9000_set_io()` for 8/16/32-bit bus widths; `dm9000_init_dm9000()` programs MAC/PHY and interrupt mask; `dm9000_ethtool_ops` exposes EEPROM/WoL/link settings.
- Dependencies/integration: relies on register/bit definitions from local `dm9000.h` plus platform data / DT (`dm9000_parse_dt()`), Linux MII helpers, delayed work for PHY polling, regulator and reset GPIO support, and net/core APIs (`register_netdev`, `generic_mii_ioctl`, ethtool, PM ops).
- Risks: heavy dependence on preserving the DM9000 address register across concurrent accesses; mixed `spin_lock_irqsave` and `addr_lock` mutex discipline is critical around PHY/EEPROM operations; RX path directly trusts FIFO framing and only partially recovers from bad lengths/status; `dm9000_probe()` appears to read MAC from chip into local `addr[]` but then calls `eth_hw_addr_set(ndev, pdata->dev_addr)`, which looks inconsistent with the surrounding logic.
- Study notes: follow the lifecycle `probe -> init/reset -> open -> interrupt/RX/TX -> stop/remove`; compare how `tx_pkt_cnt` implements a tiny 2-packet transmit queue; note distinction between internal/simple PHY polling (`TYPE_DM9000E`) and interrupt-driven link change on newer parts.

## `sources/bpf-next/drivers/net/ethernet/davicom/dm9000.h`
- Purpose: register map and bit definitions for the DM9000 family used by `dm9000.c`.
- Important symbols/configuration: register offsets (`DM9000_NCR`, `DM9000_ISR`, `DM9000_IMR`, FIFO commands, EEPROM/PHY registers), chip IDs/revisions (`DM9000_ID`, `CHIPR_DM9000A/B`), RX/TX/WoL/EEPROM/MII bitfields, and `DM9000_PKT_MAX`.
- Dependencies/integration: consumed directly by the driver’s low-level register access, init/reset flow, packet handling, ethtool EEPROM access, and PHY control.
- Risks: correctness depends on exact bit semantics; several register names imply 16-bit semantics on a 32-bit-aligned layout, which matters for bus-width-sensitive accessors in `dm9000.c`.
- Study notes: useful anchor for reading `dm9000_init_dm9000()`, `dm9000_rx()`, and `dm9000_set_wol()` because those functions mostly translate these constants into behavior.

## `sources/bpf-next/drivers/net/ethernet/davicom/dm9051.c`
- Purpose: SPI/regmap-based Linux netdev driver for the Davicom DM9051, with MDIO/PHY integration, threaded IRQ RX/TX servicing, EEPROM access, multicast filtering, and ethtool pause support.
- Important symbols/configuration: `struct board_info` stores SPI, regmap, PHY, queued TX skbs, work items, and RX control state; two regmaps (`regmap_dm`, `regmap_dmbulk`) split single-register vs bulk/no-inc operations; `dm9051_loop_rx()` and `dm9051_loop_tx()` are the core data paths; `dm9051_all_start/stop/restart()` encapsulate device state transitions.
- Dependencies/integration: depends on local `dm9051.h`, Linux SPI/regmap APIs, phylib (`mii_bus`, `phy_connect`, `phy_start`), threaded IRQs, workqueues, skb queueing, and ethtool PHY helpers.
- Risks: correctness depends on serialized SPI/register access via both `spi_lockm` and regmap lock hooks; RX recovery resets the whole core on malformed status/oversize packets, which is simple but disruptive; TX path is fully software-queued and asynchronous, so queue watermark tuning affects latency/backpressure.
- Study notes: this driver is structurally newer than `dm9000.c`: regmap replaces raw I/O, phylib replaces ad hoc MII polling, and RX mode changes are deferred via workqueues rather than done inline under interrupt context.

## `sources/bpf-next/drivers/net/ethernet/davicom/dm9051.h`
- Purpose: register definitions, bit masks, constants, and small helpers for the DM9051 SPI driver.
- Important symbols/configuration: offsets for MAC/PHY/EEPROM registers, SPI memory command registers (`DM_SPI_MRCMDX`, `DM_SPI_MRCMD`, `DM_SPI_MWCMD`), RX/TX/WoL/interrupt bit definitions, queue watermarks, `DM_EEPROM_MAGIC`, and `to_dm9051_board()`.
- Dependencies/integration: consumed throughout `dm9051.c` for regmap reads/writes, IRQ clearing, EEPROM/PHY emulation, pause control, and RX/TX handling.
- Risks: shared `DM_EEPROM_MAGIC` naming differs from `dm9000.h`’s value and meaning; header exposes `sizeof(struct dm9051_rxhdr)` before the struct is defined in the C file, so the C file’s include order and compilation context matter.
- Study notes: this header shows the SPI-visible register space differs from the older DM9000 parallel-bus layout even where names are similar.

## `sources/bpf-next/drivers/net/ethernet/dec/Kconfig`
- Purpose: vendor-level Kconfig menu for DEC Ethernet drivers.
- Important symbols/configuration: `NET_VENDOR_DEC` boolean gate, default `y`, depends on `PCI || EISA || CARDBUS`, and sources only `drivers/net/ethernet/dec/tulip/Kconfig`.
- Dependencies/integration: acts purely as configuration plumbing above the Tulip-family submenu.
- Risks: no direct code risk; build visibility of DEC drivers is entirely hidden if this vendor gate is disabled.
- Study notes: useful for tracing how Tulip and related drivers become selectable in kernel config.

## `sources/bpf-next/drivers/net/ethernet/dec/Makefile`
- Purpose: vendor-level build glue for DEC Ethernet drivers.
- Important symbols/configuration: only `obj-$(CONFIG_NET_TULIP) += tulip/`.
- Dependencies/integration: ties the vendor menu to the Tulip subdirectory build.
- Risks: none beyond configuration reachability.
- Study notes: confirms the DEC subtree in this prompt is effectively the Tulip family plus related descendants.

## `sources/bpf-next/drivers/net/ethernet/dec/tulip/21142.c`
- Purpose: DC21142/DC21143-specific media-selection and link-change logic used by the shared Tulip driver.
- Important symbols/configuration: CSR programming tables `t21142_csr13/14/15`; `t21142_media_task()` handles periodic/autosense logic; `t21142_start_nway()` triggers autonegotiation; `t21142_lnk_change()` handles link interrupts and negotiated media transitions.
- Dependencies/integration: tightly coupled to `struct tulip_private`, timer/work infrastructure, shared helpers like `tulip_check_duplex`, `tulip_select_media`, `tulip_restart_rxtx`, and register names from `tulip.h`.
- Risks: media-state machine is register- and board-table-sensitive, with multiple fallback branches for NWay failure and sensed link beat; wrong CSR programming can flap links or select bad duplex/media.
- Study notes: this file is not a full driver; it is a chip-specific policy module plugged into the broader Tulip core.

## `sources/bpf-next/drivers/net/ethernet/dec/tulip/Kconfig`
- Purpose: Kconfig menu for the Tulip family and related compatible drivers.
- Important symbols/configuration: top-level `NET_TULIP`; suboptions for `DE2104X`, `TULIP`, `WINBOND_840`, `DM9102`, `ULI526X`, `PCMCIA_XIRCOM`; tuning options like `DE2104X_DSL`, `TULIP_MWI`, `TULIP_MMIO`, `TULIP_NAPI`, `TULIP_NAPI_HW_MITIGATION`; `TULIP_DM910X` forced on for `SPARC`.
- Dependencies/integration: drives which objects from `tulip/Makefile` are built and which code paths are compiled (`CONFIG_TULIP_NAPI`, descriptor skip length, etc.).
- Risks: several options explicitly trade stability vs performance (`TULIP_MMIO`, interrupt mitigation, NAPI); `DE2104X_DSL` changes descriptor layout ABI seen by the device.
- Study notes: this file explains many compile-time conditionals present in `de2104x.c`, `interrupt.c`, and `dmfe.c`.

## `sources/bpf-next/drivers/net/ethernet/dec/tulip/Makefile`
- Purpose: object list and build composition for Tulip-family drivers.
- Important symbols/configuration: sets `-DDEBUG` when `CONFIG_NET_TULIP`; standalone module objects for `xircom_cb`, `dmfe`, `winbond-840`, `de2104x`, `tulip`, `uli526x`; composite `tulip-objs` includes `eeprom.o`, `interrupt.o`, `media.o`, `timer.o`, `tulip_core.o`, `21142.o`, `pnic.o`, `pnic2.o`.
- Dependencies/integration: shows `21142.c`, `eeprom.c`, and `interrupt.c` are support units within the single `tulip` driver, while `de2104x.c` and `dmfe.c` are separate drivers in the same family directory.
- Risks: `-DDEBUG` can alter logging/codepaths conditionally compiled in older driver code.
- Study notes: useful map for understanding which source files are linked together versus merely colocated.

## `sources/bpf-next/drivers/net/ethernet/dec/tulip/de2104x.c`
- Purpose: standalone PCI Ethernet driver for Intel/Digital 21040/21041 chips, including DMA ring management, media handling, EEPROM/SROM parsing, ethtool, and suspend/resume.
- Important symbols/configuration: `struct de_private` owns DMA rings, media tables, timers, EEPROM copy, and PCI/netdev state; descriptor/ring macros (`DE_RX_RING_SIZE`, `DE_TX_RING_SIZE`, `DescOwn`, etc.); media enum and per-chip CSR tables; `de_open()/de_close()`, `de_rx()/de_tx()`, `de_set_media()`, and `de21041_get_srom_info()` are key logic centers.
- Dependencies/integration: uses PCI DMA APIs, MMIO CSR access, timer-based media sensing, ethtool link/eeprom/reg dump support, and direct MII/SIA-like register programming rather than phylib.
- Risks: old-style DMA-ring logic is sensitive to ownership bits, barriers, and mapping lifetime; media handling mixes fixed transceiver tables with parsed SROM data and fallback defaults; suspend/resume and tx-timeout paths manually reconstruct hardware/rings.
- Study notes: this file contains both hardware data-plane code and substantial board-description parsing; reading `de21041_get_srom_info()` alongside `de_set_media()` clarifies how EEPROM media capabilities drive runtime link selection.

## `sources/bpf-next/drivers/net/ethernet/dec/tulip/dmfe.c`
- Purpose: standalone PCI driver for Davicom DM910x/DM9009-class NICs within the Tulip-family tree, with custom descriptor format, SROM parsing, PHY bit-banging, HomePNA support, timer-based recovery, and basic ethtool WoL.
- Important symbols/configuration: `struct dmfe_board_info` contains descriptor pools, tx/rx ring pointers, PHY/media state, HPNA settings, WOL mode, and stats; module params (`debug`, `mode`, `cr6set`, `chkmode`, `HPNA_*`, `SF_mode`) materially alter behavior; `dmfe_init_dm910x()`, `dmfe_start_xmit()`, `dmfe_rx_packet()`, and `dmfe_timer()` are core paths.
- Dependencies/integration: uses PCI I/O-mapped registers, coherent DMA for descriptors and TX buffer pool, custom serial ROM and MII bit-banging, netdev APIs, and optional OF check on SPARC to defer some onboard devices to the main Tulip driver.
- Risks: highly stateful legacy code with manual queue accounting (`tx_packet_cnt`, `tx_queue_cnt`, `rx_avail_cnt`), periodic reset heuristics, and special-case chip/board revisions; RX path contains direct CRC recheck in “check mode”; PHY access is hand-rolled and timing-sensitive.
- Study notes: unlike `de2104x.c`, this driver embeds board policy, PHY management, and recovery in one large file; the timer is a major control loop for link sensing, timeout detection, and reset escalation.

## `sources/bpf-next/drivers/net/ethernet/dec/tulip/eeprom.c`
- Purpose: EEPROM/SROM parsing support for the shared Tulip driver, including fixups for old/nonstandard boards and a low-level serial EEPROM reader.
- Important symbols/configuration: `eeprom_fixups[]` substitutes media tables for known broken EEPROM layouts; `tulip_build_fake_mediatable()` synthesizes a media table for certain platforms; `tulip_parse_eeprom()` builds `struct mediatable`/`medialeaf` from raw EEPROM data; `tulip_read_eeprom()` bit-bangs CSR9.
- Dependencies/integration: feeds parsed media capabilities into `struct tulip_private` fields such as `mtable`, `sym_advertise`, and flags consumed by Tulip core/media code.
- Risks: parser handles multiple legacy formats and vendor quirks, so pointer arithmetic and bounds checks are critical; multiport-board reuse of `last_mediatable`/`last_ee_data` is stateful and assumes probe ordering.
- Study notes: this file explains where Tulip media knowledge comes from; it is the bridge between raw EEPROM bytes and the higher-level media-switching code in files like `21142.c`.

## `sources/bpf-next/drivers/net/ethernet/dec/tulip/interrupt.c`
- Purpose: interrupt and RX-polling support for the shared Tulip driver, with both NAPI and non-NAPI receive paths, RX refill, TX completion cleanup, and interrupt mitigation support.
- Important symbols/configuration: global tuning vars `tulip_rx_copybreak` and `tulip_max_interrupt_work`; `tulip_refill_rx()`, `tulip_poll()` or `tulip_rx()`, `phy_interrupt()`, and `tulip_interrupt()`; optional hardware mitigation table under `CONFIG_TULIP_NAPI_HW_MITIGATION`.
- Dependencies/integration: tightly bound to `struct tulip_private`, shared CSR/register definitions, DMA-mapped RX/TX rings, and Tulip core helpers like `tulip_restart_rxtx()` and `tulip_start_rxtx()`.
- Risks: interrupt logic is explicitly complex, especially around NAPI masking/ack ordering and old hardware quirks; RX ownership handling, refill timing, and error accounting are easy places for dropped packets or stalls; mitigation code changes IRQ latency/throughput tradeoffs.
- Study notes: this file is the operational core of the shared Tulip driver; compare NAPI vs non-NAPI branches to understand how the same ring format is serviced under two interrupt models.
