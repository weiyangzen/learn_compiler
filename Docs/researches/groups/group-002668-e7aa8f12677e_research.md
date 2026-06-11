## `sources/bpf-next/drivers/net/ethernet/ti/icssg/icssg_config.c`
- Purpose: programs ICSSG runtime state before firmware starts or when link/switch state changes: MII/MIIG registers, queue memories, packet descriptors, VLAN/FDB tables, port-state commands, and firmware management messages.
- Important symbols: `hwq_map` hard-codes per-slice queue numbers and shared-RAM packet-descriptor regions; `icssg_config()` is the main bring-up entry; `icssg_set_port_state()` sends one of `enum icssg_port_state_cmd` via the DRAM `MGR_R30_CMD_OFFSET` mailbox; `icssg_send_fdb_msg()` uses HW queues 56-63/40-41 for command/response exchange.
- Dependencies/config: relies on `regmap` access to `mii_rt`/`miig_rt`, shared RAM/DRAM mappings in `struct prueth`, offsets from `icssg_switch_map.h`, MII/RGMII helpers from `icssg_mii_rt.h`, and queue helpers from `icssg_queues.c`. Buffer layout depends on `pdata.banked_ms_ram` and 64 KiB alignment.
- Integration role: called from `prueth_emac_common_start()` to zero config RAM, initialize queues, set interface mode, write RX flow base IDs, configure MSMC pools for either EMAC or firmware-offload/switch mode, and seed firmware-visible structures. Also provides runtime hooks for FDB/VLAN/PVID operations used by switchdev and multicast handling.
- Risks: heavy firmware ABI coupling through fixed offsets, queue IDs, descriptor sizes, and bitmasks; `icssg_vtbl_modify()` only protects one byte field with a spinlock, so any wider table semantics stay firmware-dependent; `icssg_fdb_lookup()` only scans four returned slots, matching bucket size assumptions; timeouts in `icssg_set_port_state()` and `icssg_send_fdb_msg()` are hard-coded and operationally important.
- Study notes: pay attention to the two MII init paths (`_fw_offload` vs normal) because TX mux polarity flips between modes/slices; IPG programming differs for SR1 and non-SR1; EMAC mode and switch/HSR mode share many primitives but use different buffer-pool population rules.

## `sources/bpf-next/drivers/net/ethernet/ti/icssg/icssg_config.h`
- Purpose: central firmware/driver ABI header for config RAM layouts, MSMC pool sizing, management command formats, queue IDs, FDB/VLAN entry formats, and SR1-specific configuration structures.
- Important symbols: `struct icssg_buffer_pool_cfg`, `struct icssg_flow_cfg`, `struct icssg_r30_cmd`, `struct mgmt_cmd`, `struct mgmt_cmd_rsp`, `struct prueth_vlan_tbl`, `struct prueth_fdb_slot`, and `struct icssg_sr1_config`.
- Configuration constants: defines EMAC vs switch MSMC sizing (`PRUETH_*_TOTAL_BUF_SIZE*`), firmware command types/headers, queue numbers for command/response/timestamp traffic, packet descriptor sizes/counts, and FDB flag bits like `ICSSG_FDB_ENTRY_P0_MEMBERSHIP` and `ICSSG_FDB_ENTRY_VALID`.
- Dependencies: depends on switch/FDB size macros from `icssg_switch_map.h` and Linux endian/packing conventions; consumed broadly by `icssg_config.c`, `icssg_prueth*.c`, and switchdev logic.
- Risks: ABI is extremely brittle because structure packing and offsets must match firmware expectations exactly; VLAN/PVID support is explicitly 8-bit (`only 256 VLANs are supported`), while Linux bridge/VLAN APIs can carry larger VIDs; SR1 and later revisions share names but not full semantics.
- Study notes: this file is the best map of host<->firmware contracts; the queue constants and FDB flag meanings explain most higher-level control paths elsewhere.

## `sources/bpf-next/drivers/net/ethernet/ti/icssg/icssg_ethtool.c`
- Purpose: implements `ethtool_ops` for driver info, PHY settings, EEE, timestamp capability reporting, statistics, coalescing, channel count control, and RMON histograms.
- Important symbols: `icssg_ethtool_ops`; `emac_get_sset_count()/get_strings()/get_ethtool_stats()` expose MIIG and optional PA stats; `emac_set_channels()` changes `emac->tx_ch_num` only while interface is down; `emac_get_rmon_stats()` derives histogram/RMON data by stat-name lookup.
- Dependencies: delegated PHY operations use generic PHY ethtool helpers; timestamp info depends on `icss_iep_get_ptp_clock_idx`; stat lists come from `icssg_stats.h`; channel limits depend on `PRUETH_MAX_TX_QUEUES` and `is_sr1`.
- Integration role: user-space observability and tuning layer on top of `prueth_emac` state, especially queue/coalesce settings later consumed during open and TX pacing.
- Risks: channel changes are mostly just state updates and assume later reopen/reinit will honor them; SR1 hides one extra firmware management TX channel by adding/subtracting one, which is easy to misunderstand; `emac_get_rmon_stats()` repeatedly does string-based lookups, so correctness depends on stat naming staying aligned.
- Study notes: non-standard stats exclude entries flagged `standard_stats`; PA stats disappear cleanly when `pa_stats` regmap is absent.

## `sources/bpf-next/drivers/net/ethernet/ti/icssg/icssg_mii_cfg.c`
- Purpose: small register-programming helper layer for MII/MIIG runtime configuration: IPG, MTU frame bounds, RGMII duplex/speed/in-band bits, and interface mode selection.
- Important symbols: `icssg_mii_update_ipg()`, `icssg_mii_update_mtu()`, `icssg_update_rgmii_cfg()`, `icssg_miig_set_interface_mode()`, `icssg_rgmii_get_speed()`, `icssg_rgmii_get_fullduplex()`.
- Dependencies: uses register offsets and bitfields from `icssg_mii_rt.h`; caller passes `struct regmap *` and `struct prueth_emac *`.
- Integration role: invoked from config and link-adjust paths so higher-level code does not open-code MIIG register masks.
- Risks: `icssg_mii_update_ipg()` preserves `TX_IPG0` around a `TX_IPG1` write, implying hardware side effects/order sensitivity; `icssg_miig_set_interface_mode()` ends with a readback but ignores the value, so it only acts as a posted-write flush.
- Study notes: duplex/speed values are encoded differently between firmware command words and MIIG register bitfields; SR1 speed-setting code reuses the getter helpers.

## `sources/bpf-next/drivers/net/ethernet/ti/icssg/icssg_mii_rt.h`
- Purpose: register and bitfield definition header for the PRUSS MII_RT and MIIG runtime blocks.
- Important symbols: register offsets like `PRUSS_MII_RT_TXCFG0`, `PRUSS_MII_RT_TX_IPG0`, `ICSSG_CFG_OFFSET`, `RGMII_CFG_OFFSET`; bit masks for RX/TX config, frame length limits, MII mode selection, and RGMII speed/duplex/in-band state.
- Dependencies: included by config, MII helper, and main driver files; also declares helper prototypes.
- Integration role: establishes the hardware programming vocabulary used everywhere the driver touches low-level ICSSG link logic.
- Risks: several bit names are revision-specific (`TX_IPG_WIRE_CLK_EN` comment says SR2.0 onwards); the header mixes “set” bits and “status” bits for RGMII, so callers must choose the right ones.
- Study notes: `ICSS_MII0/1` constants drive many slice conditionals; `enum mii_mode` only distinguishes MII vs RGMII, matching current visible driver scope.

## `sources/bpf-next/drivers/net/ethernet/ti/icssg/icssg_prueth.c`
- Purpose: main non-SR1 ICSSG Ethernet driver implementation covering firmware boot/shutdown, netdev open/stop, PHY/link handling, timestamping/PTP clockops, multicast/VLAN/FDB management, XDP/XSK support, bridge/HSR mode transitions, device-tree probe/remove, and notifier registration.
- Important symbols: `prueth_emac_common_start()/stop()` coordinate shared bring-up; `emac_adjust_link()` pushes duplex/speed/IPG/port-state changes into firmware; `emac_ndo_open()/stop()` manage DMA channels, IRQs, NAPI, firmware init, and PHY; `prueth_probe()` wires DT resources, PRUSS memories, SRAM pools, IEPs, firmware names, and per-port netdevs.
- Dependencies/config: depends on PRUSS remoteproc APIs, K3 UDMA glue, switchdev, PHY, VLAN/HSR helpers, `icssg_config.c`, classifier helpers, timestamp helpers, and `pdata` quirks (`switch_mode`, `banked_ms_ram`, `quirk_10m_link_issue`). Firmware file names come from DT and are transformed for switch/HSR/PRP modes by substring replacement.
- Integration role: central orchestrator between Linux netdev model and ICSSG firmware. It switches firmware personalities (EMAC/switch/HSR/PRP), updates hardware offload tables, and exposes XDP/XSK and timestamping to the stack.
- Risks: restart/mode-switch paths are complex and shared across both ports; many operations assume both MAC slots exist or are restartable together; HSR multicast synchronization has subtle refcount/synced-bit logic and manual post-processing because kernel address syncing does not emit all callbacks; XSK enable/disable tears down RX while interface may still be running and depends on correct port state transitions.
- Study notes: `emacs_initialized` gates shared firmware lifetime; switch mode only activates when both physical ports join the same bridge; HSR offload mode similarly requires both ports linked to the same HSR master and supported protocol version.

## `sources/bpf-next/drivers/net/ethernet/ti/icssg/icssg_prueth.h`
- Purpose: top-level private header for runtime state, constants, queue limits, feature flags, DMA/NAPI channel structs, platform data, firmware-name tables, and exported helper prototypes.
- Important symbols: `struct prueth_emac` is the per-port state carrier; `struct prueth` is the device-global state; `PRUETH_MAX_TX_QUEUES`, `PRUETH_MAX_TX_TS_REQUESTS`, `ICSSG_MIN_COALESCE_USECS`, VLAN defaults, and `prueth_emac_slice()` are key shared definitions.
- Dependencies: pulls in networking, PRUSS, DMA, XDP/XSK, and local ABI headers `icssg_config.h`, `icss_iep.h`, `icssg_switch_map.h`.
- Integration role: shared contract across all ICSSG source files; almost every subsystem mutates fields here.
- Risks: `struct prueth_emac` mixes fast-path DMA, PHY/link, timestamping, VLAN multicast, and XDP/XSK state, so lifecycle ordering matters; prototype surface is wide, reflecting tight internal coupling; `vlan_mcast_list[MAX_VLAN_ID]` hard-bakes 256-entry VLAN assumptions into memory layout.
- Study notes: comments clearly separate host-visible ports from firmware/switch physical ports; the helper prototypes show subsystem boundaries even when implementations are elsewhere.

## `sources/bpf-next/drivers/net/ethernet/ti/icssg/icssg_prueth_sr1.c`
- Purpose: SR1.0-specific driver variant with a different firmware ABI and lifecycle: per-port PRU/RTU boot, management RX flows for command responses and TX timestamps, SR1 config block layout, and simpler EMAC-only operation.
- Important symbols: `icssg_config_sr1()` writes `struct icssg_sr1_config` into shared RAM; `emac_send_command_sr1()` sends firmware commands as management packets over the highest-priority TX channel; `emac_adjust_link_sr1()` updates RGMII/IPG and sends speed/duplex commands; `prueth_process_rx_mgm()` services management RX queues.
- Dependencies/config: reuses common DMA, stats, PHY, and MII helper layers, but uses SR1 constants from `icssg_config.h` and a dedicated built-in firmware-name table `icssg_sr1_emac_firmwares`.
- Integration role: parallel implementation for older silicon where firmware capabilities differ materially from SR2+. Notably there is no switchdev/bridge/HSR path here, and timestamp responses come through management RX rather than the non-SR1 queue protocol.
- Risks: `emac_send_command_sr1()` returns the raw completion-timeout value rather than normalizing to errno, so callers must interpret `0`/nonzero carefully; `prueth_process_rx_mgm()` replenishes the regular RX channel (`&emac->rx_chns`) after consuming from `rx_mgm_chn`, which is unusual and worth double-checking; only one user TX queue is exposed because multiple channels caused timeouts.
- Study notes: this file is best read as a separate driver sharing common helpers, not as a small delta; SR1 link handling omits explicit port-state enable/disable mailbox commands seen in the newer driver.

## `sources/bpf-next/drivers/net/ethernet/ti/icssg/icssg_queues.c`
- Purpose: tiny helper layer for MIIG hardware queue pop/push/level operations.
- Important symbols: `icssg_queue_pop()`, `icssg_queue_push()`, `icssg_queue_level()`.
- Dependencies: uses `prueth->miig_rt` regmap and fixed queue register offsets duplicated from config code.
- Integration role: backing API for firmware command/response/timestamp queue exchange and queue-based descriptor initialization.
- Risks: empty-queue and invalid-queue conditions both collapse to `-EINVAL`, so callers cannot distinguish exhaustion from misuse; no locking here, so correctness depends on higher-level serialization and hardware semantics.
- Study notes: queue register addresses imply a hardware FIFO interface where reading `ICSSG_QUEUE_OFFSET + 4*q` pops an entry after count check.

## `sources/bpf-next/drivers/net/ethernet/ti/icssg/icssg_stats.c`
- Purpose: reads, clears, accumulates, and periodically refreshes ICSSG MIIG and PA statistics.
- Important symbols: `emac_update_hardware_stats()`, `icssg_stats_work_handler()`, `emac_get_stat_by_name()`.
- Dependencies: stat descriptors from `icssg_stats.h`; regmap access to `miig_rt` and optional `pa_stats`; `stats_base[]` selects per-slice MMIO windows.
- Integration role: feeds ethtool stats/RMON and background maintenance via delayed work.
- Risks: `emac_get_stat_by_name()` indexes `emac->stats` by `offset / sizeof(u32)` after matching by name, while the update path indexes sequentially by descriptor position; this only works if the descriptor table order exactly matches the struct field offsets with no gaps. MII mode TX stats are remapped to the opposite slice only for a certain offset range, so future stat additions in that range must preserve assumptions.
- Study notes: MIIG counters are clear-on-read, implemented by reading then writing back the same value; TX byte stats are adjusted by subtracting `tx_pkt_cnt * 8`, presumably removing preamble overhead.

## `sources/bpf-next/drivers/net/ethernet/ti/icssg/icssg_stats.h`
- Purpose: defines the shape and exported names of MIIG and firmware PA counters, plus polling cadence.
- Important symbols: `struct miig_stats_regs`, `struct icssg_miig_stats`, `icssg_all_miig_stats[]`, `struct icssg_pa_stats`, `icssg_all_pa_stats[]`, `STATS_TIME_LIMIT_1G_MS`.
- Dependencies: relies on offsets from `offsetof(struct miig_stats_regs, ...)` and PA-stat numeric offsets from `icssg_switch_map.h`.
- Integration role: single source of truth for ethtool-visible statistic names, ordering, and which counters are considered “standard” vs custom.
- Risks: the sequential-offsetof scheme ties correctness to exact struct ordering and 32-bit packing; renaming a stat string breaks `emac_get_stat_by_name()` callers; PA offsets must match firmware-exported memory map exactly.
- Study notes: “standard” flags determine which MIIG stats are hidden from custom ethtool strings because the standard netdev stats path already covers them.

## `sources/bpf-next/drivers/net/ethernet/ti/icssg/icssg_switch_map.h`
- Purpose: firmware/shared-memory map header for ICSSG switch/host ABI: FDB sizes, link-speed encodings, shared RAM offsets, packet-descriptor regions, timestamp control blocks, TAS/preemption areas, flow-ID offsets, PA stats offsets, and mailbox/config locations.
- Important symbols: descriptor base offsets like `PORT_DESC0_HI`, timing offsets like `TIMESYNC_FW_WC_CYCLECOUNT_OFFSET`, config offsets like `PSI_L_REGULAR_FLOW_ID_BASE_OFFSET`, `MGR_R30_CMD_OFFSET`, and PA stat constants such as `FW_RTU_PKT_DROP`.
- Dependencies: consumed by config, stats, timestamp, and main-driver code.
- Integration role: this is the firmware memory-map definition that makes the rest of the driver possible; many writes in `icssg_config.c` and `icssg_prueth.c` are raw accesses into these offsets.
- Risks: comments already note some values must track firmware bucket sizing because they affect FDB aging; any firmware ABI drift here would silently corrupt behavior; VLAN table comments mention 4096 VIDs while the driver only uses 256.
- Study notes: this file is the quickest way to decode what a given DRAM/SHRAM offset in the driver represents.

## `sources/bpf-next/drivers/net/ethernet/ti/icssg/icssg_switchdev.c`
- Purpose: switchdev integration for bridge/STP/VLAN/MDB/FDB offload when the device runs in hardware switch mode.
- Important symbols: `prueth_switchdev_attr_set()` handles STP and bridge flags; `prueth_switchdev_event_work()` asynchronously processes FDB add/del events; VLAN/MDB helpers call into `icssg_vtbl_modify()`, `icssg_set_pvid()`, and `icssg_fdb_add_del()`.
- Dependencies: Linux switchdev notifier APIs, bridge flags, and core driver FDB/VLAN primitives; gated by `prueth_dev_check()` so it only applies to running ICSSG ports in switch mode.
- Integration role: translates Linux bridge/switchdev objects into firmware table updates. It also marks successfully added local FDB entries as offloaded with `SWITCHDEV_FDB_OFFLOADED`.
- Risks: FDB event worker only acts when the address equals `emac->mac_addr`, so it is narrowly scoped and may not cover broader bridge-learned FDB cases; notifier paths allocate/copy MAC addresses under `GFP_ATOMIC`, so failure leads to dropped notifications; bridge VLAN handling ignores VIDs above 255 by design.
- Study notes: CPU-port handling is explicit via `netif_is_bridge_master(orig_dev)`, mapping Linux bridge master state onto `PRUETH_PORT_HOST`.

## `sources/bpf-next/drivers/net/ethernet/ti/icssg/icssg_switchdev.h`
- Purpose: minimal interface header for switchdev registration helpers and the `prueth_dev_check()` mode predicate.
- Important symbols: `prueth_switchdev_register_notifiers()`, `prueth_switchdev_unregister_notifiers()`, `prueth_dev_check()`.
- Dependencies: includes `icssg_prueth.h`.
- Integration role: keeps switchdev-specific exports isolated from the larger private header surface.
- Risks: none in isolation; it is a thin declaration file.
- Study notes: `prueth_dev_check()` is central to notifier filtering and encodes “ICSSG port + running + switch mode” as the eligibility condition.
