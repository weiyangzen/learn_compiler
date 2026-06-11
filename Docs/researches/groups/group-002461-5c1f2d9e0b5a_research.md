## `sources/bpf-next/drivers/net/ethernet/google/gve/gve_tx_dqo.c`
- Purpose: DQO transmit path for Google Virtual Ethernet, covering ring/QPL allocation, SKB/XDP/XSK submission, completion handling, timeout/miss/reinjection flows, and queue wake/stop logic.
- Important symbols: `gve_tx_alloc_ring_dqo()`/`gve_tx_free_ring_dqo()` manage DMA rings and pending-packet pools; `gve_try_tx_skb()` and `gve_tx_dqo()` are the netdev TX fast path; `gve_xdp_xmit_dqo()`/`gve_xsk_tx_dqo()` handle XDP frame and AF_XDP TX; `gve_clean_tx_done_dqo()` consumes completion descriptors; `gve_handle_miss_completion()` plus timeout lists model the DQO miss/reinjection protocol.
- Dependencies/integration: uses `gve.h`, admin/QPL helpers, Linux SKB/DMA/XDP APIs, NAPI queue control, and shared notify-block plumbing from `gve_utils`; integrates with doorbells, queue page lists, and DQO completion descriptors defined elsewhere.
- Risks/study notes: heavy lockless state exchange via atomics/`mb()`/DMA barriers; correctness depends on descriptor accounting, completion tag lifecycle, and QPL free-list integrity; TSO eligibility is constrained by hardware buffer-per-segment rules; miss/reinjection timeout paths deliberately keep tags allocated after freeing packet resources, which is subtle and worth tracing first.

## `sources/bpf-next/drivers/net/ethernet/google/gve/gve_utils.c`
- Purpose: small shared helpers for binding TX/RX rings to notification blocks, copying RX data into SKBs, page-bias accounting, and NAPI registration/removal.
- Important symbols: `gve_tx_add_to_block()`/`gve_rx_add_to_block()` attach rings and assign notify IDs; `gve_rx_copy_data()` and `gve_rx_copy()` build copied RX SKBs; `gve_dec_pagecnt_bias()` refreshes page ref biasing; `gve_add_napi()`/`gve_remove_napi()` wrap locked NAPI+IRQ setup.
- Dependencies/integration: depends on `gve.h` queue-index mapping helpers and Linux netdev/NAPI/page APIs; used by DQO and likely non-DQO paths for block management.
- Risks/study notes: `gve_tx_add_to_block()` also programs XPS CPU masks, so queue-to-CPU placement lives here; page bias refill logic assumes page refcount arithmetic stays in sync with the driver’s recycling model.

## `sources/bpf-next/drivers/net/ethernet/google/gve/gve_utils.h`
- Purpose: declarations for the shared GVE utility helpers.
- Important symbols/config: exports ring/block attachment helpers, RX copy helpers, pagecnt-bias maintenance, and NAPI add/remove wrappers.
- Dependencies/integration: includes `linux/etherdevice.h` and `gve.h`; intended as the shared interface for GVE RX/TX implementation files.
- Risks/study notes: minimal surface, but it marks which cross-file utilities are relied on by ring lifecycle and RX copy code.

## `sources/bpf-next/drivers/net/ethernet/hisilicon/Kconfig`
- Purpose: Kconfig menu for Hisilicon Ethernet drivers/frameworks.
- Important symbols/config: vendor gate `NET_VENDOR_HISILICON`; platform drivers `HIX5HD2_GMAC`, `HISI_FEMAC`, `HIP04_ETH`, `HIBMCGE`; framework layers `HNS`, `HNS_MDIO`, `HNS_DSAF`, `HNS_ENET`, `HNS3`, `HNS3_HCLGE`, `HNS3_HCLGEVF`, `HNS3_ENET`, `HNS3_DCB`.
- Dependencies/integration: encodes build-time dependencies on `PCI`, `OF`, `ACPI`, `PHYLIB`, `PAGE_POOL`, `MFD_SYSCON`, `DCB`, `INET`, `64BIT`, etc.; controls which subdirectories the Makefiles build.
- Risks/study notes: `HI13X1_GMAC` is a bool layered on `HIP04_ETH`, so parts of `hip04_eth.c` compile differently under `CONFIG_HI13X1_GMAC`; HNS3 is split into framework and clients.

## `sources/bpf-next/drivers/net/ethernet/hisilicon/Makefile`
- Purpose: top-level build map for Hisilicon Ethernet drivers.
- Important symbols/config: `obj-$(CONFIG_...)` entries wire Kconfig selections to objects/subdirs; `CONFIG_HNS` and `CONFIG_HNS3` recurse into `hns/` and `hns3/`.
- Dependencies/integration: directly matches Kconfig symbol names; `hibmcge/` is a submodule directory rather than a single object.
- Risks/study notes: useful as the quickest manifest of which codepaths belong to the same driver family and which are standalone platform/PCI drivers.

## `sources/bpf-next/drivers/net/ethernet/hisilicon/hibmcge/Makefile`
- Purpose: build recipe for the `hibmcge` PCI BMC Gigabit Ethernet driver.
- Important symbols/config: `ccflags-y += -I$(src)` exposes local headers; `hibmcge-objs` lists the module composition, including main/hw/mdio/irq/txrx/debugfs/error/diagnose pieces.
- Dependencies/integration: built when `CONFIG_HIBMCGE` is enabled; consolidates the multi-file driver into `hibmcge.o`.
- Risks/study notes: object list is the best high-level dependency map for the driver’s internal subsystems.

## `sources/bpf-next/drivers/net/ethernet/hisilicon/hibmcge/hbg_common.h`
- Purpose: shared core types/constants/state definitions for `hibmcge`.
- Important symbols: enums for direction, TX state, NIC state bits, reset type; central structs `hbg_buffer`, `hbg_ring`, `hbg_dev_specs`, `hbg_irq_info`, `hbg_vector`, `hbg_mac`, `hbg_mac_filter`, `hbg_stats`, `hbg_priv`; packet head sizing constants and IRQ/vector counts.
- Dependencies/integration: includes networking, PCI, page-pool helpers, and `hbg_reg.h`; every driver component uses `hbg_priv` and the ring/buffer/state layouts defined here.
- Risks/study notes: `state` is a bitset shared across IRQ/work/reset paths; `hbg_stats` is large and many modules write into it directly; `hbg_ring` unions `head/ntc` and `tail/ntu`, so TX/RX code uses the same storage with different semantics.

## `sources/bpf-next/drivers/net/ethernet/hisilicon/hibmcge/hbg_debugfs.c`
- Purpose: debugfs reporting for ring state, IRQ counters, MAC filter contents, and NIC/reset state.
- Important symbols: `hbg_dbg_ring()`, per-file seq callbacks in `hbg_dbg_infos[]`, global root `hbg_dbgfs_root`, and init/register/unregister helpers.
- Dependencies/integration: reads driver/hardware state through `hbg_hw_*`, queue helpers from `hbg_txrx.h`, and `hbg_reg_read_field`; registered from `hbg_main.c`.
- Risks/study notes: read-only instrumentation, but it assumes `priv->vectors.info_array` and MAC table storage are initialized; `hbg_debugfs_init()` intentionally ignores failure because debugfs is non-critical.

## `sources/bpf-next/drivers/net/ethernet/hisilicon/hibmcge/hbg_debugfs.h`
- Purpose: debugfs API surface for `hibmcge`.
- Important symbols/config: exports module-level register/unregister and per-device `hbg_debugfs_init()`.
- Dependencies/integration: included by `hbg_main.c`; no standalone state.
- Risks/study notes: simple declaration header, mainly signals that debugfs setup is optional and centralized.

## `sources/bpf-next/drivers/net/ethernet/hisilicon/hibmcge/hbg_diagnose.c`
- Purpose: pushes IRQ counts, link status, and stats to firmware/BMC through a message register window when a push request bit is set.
- Important symbols: `hbg_diagnose_message`, chunked sender `hbg_push_msg_send()`/`hbg_push_data()`, static ID maps `hbg_push_irq_list[]` and `hbg_push_stats_list[]`, and top-level `hbg_diagnose_message_push()`.
- Dependencies/integration: depends on `hbg_reg.h` message header/data registers, `hbg_ethtool.h` stats-offset macros, hardware accessors, and PHY state; invoked from `hbg_service_task()`.
- Risks/study notes: data marshalling is ABI-like because numeric IDs must match BMC-side pretty-print expectations; `hbg_push_data_u64()` casts `u64 *` to `u32 *`, so layout/endian assumptions matter; no locking around stats snapshot beyond avoiding reset state.

## `sources/bpf-next/drivers/net/ethernet/hisilicon/hibmcge/hbg_diagnose.h`
- Purpose: declaration for the diagnose push entrypoint.
- Important symbols/config: `hbg_diagnose_message_push(struct hbg_priv *priv)`.
- Dependencies/integration: included by `hbg_main.c`; tied to the service work loop.
- Risks/study notes: small header, but it marks diagnose as a periodic control-plane feature rather than a datapath path.

## `sources/bpf-next/drivers/net/ethernet/hisilicon/hibmcge/hbg_err.c`
- Purpose: reset/rebuild and PCI AER integration for `hibmcge`.
- Important symbols: `hbg_rebuild()` reruns hardware init and restores user config; `hbg_reset_prepare()`/`hbg_reset_done()` gate reset state and event notification; `hbg_err_reset()` performs rtnl-protected close/reset/reopen; `hbg_set_pci_err_handler()` installs AER callbacks.
- Dependencies/integration: uses `hbg_hw_init()`, `hbg_hw_event_notify()`, MAC filter/pause restoration, PCI error handling, and netdev attach/detach semantics.
- Risks/study notes: resets are refused while the interface is up unless `hbg_err_reset()` first closes it; state-bit ordering is important because delayed work and PCI callbacks can race; restore logic assumes filter table index 0 always holds host MAC.

## `sources/bpf-next/drivers/net/ethernet/hisilicon/hibmcge/hbg_err.h`
- Purpose: declarations for reset/error handling entrypoints.
- Important symbols/config: exposes `hbg_set_pci_err_handler()`, `hbg_reset()`, `hbg_rebuild()`, and `hbg_err_reset()`.
- Dependencies/integration: used by main, IRQ, and ethtool reset code.
- Risks/study notes: defines the boundary between ordinary control paths and hard reset/AER recovery.

## `sources/bpf-next/drivers/net/ethernet/hisilicon/hibmcge/hbg_ethtool.c`
- Purpose: ethtool operations, stats export, register dump, pause configuration, RMON/MAC/control stats, and software accumulation of hardware counters.
- Important symbols: `hbg_ethtool_stats_info[]` and companion arrays define exported metrics and backing registers; `hbg_update_stats()` bulk-accumulates register counters into `priv->stats`; `hbg_ethtool_reset()` delegates dedicated reset to `hbg_reset()`.
- Dependencies/integration: depends on `hbg_hw` register access, PHY ethtool helpers, and offset macros from `hbg_ethtool.h`; `hbg_main.c` installs the ops.
- Risks/study notes: stats are additive via `HBG_STATS_U`, so callers must avoid double-counting frequency mistakes; many counters are “dump-and-add” 32-bit hardware registers, explaining the periodic 30-second service refresh in `hbg_main.c`; register dump type/base separation is part of the user-visible ethtool ABI.

## `sources/bpf-next/drivers/net/ethernet/hisilicon/hibmcge/hbg_ethtool.h`
- Purpose: ethtool support declarations and stats-offset helper macros.
- Important symbols/config: `HBG_STATS_FIELD_OFF`, `HBG_STATS_R`, `HBG_STATS_U`; exported `hbg_ethtool_set_ops()` and `hbg_update_stats()`.
- Dependencies/integration: macros rely on `struct hbg_stats` layout from `hbg_common.h`; used by ethtool and diagnose code.
- Risks/study notes: offset-based access is efficient but layout-sensitive, so reordering `struct hbg_stats` would affect all offset tables.

## `sources/bpf-next/drivers/net/ethernet/hisilicon/hibmcge/hbg_hw.c`
- Purpose: low-level MMIO programming for `hibmcge`: device-spec discovery, event handshakes, IRQ masking/ack, MTU/frame sizing, MAC/link control, pause/filter programming, FIFO thresholds, TX/RX descriptor submission, and initial hardware configuration.
- Important symbols: `hbg_hw_event_notify()` waits for firmware/spec validity; `hbg_hw_dev_specs_init()` fills `priv->dev_specs`; `hbg_hw_set_mtu()`, `hbg_hw_adjust_link()`, `hbg_hw_set_pause_enable()`, `hbg_hw_set_mac_filter_enable()`, and `hbg_hw_init()` are the main control primitives.
- Dependencies/integration: built on raw register macros from `hbg_reg.h` and accessor helpers from `hbg_hw.h`; consumed by main, MDIO, IRQ, txrx, ethtool, debugfs, and reset code.
- Risks/study notes: several settings encode hardware quirks, notably the MTU-dependent `BRUST_LENGTH` bit and minimum/rounded PCU frame length; `hbg_hw_adjust_link()` can schedule NP-link repair if MAC link-up polling times out.

## `sources/bpf-next/drivers/net/ethernet/hisilicon/hibmcge/hbg_hw.h`
- Purpose: register accessor helpers/macros and hardware function declarations.
- Important symbols/config: inline `hbg_reg_read/write/read64/write64`, field helpers `hbg_reg_read_field`, `hbg_field_modify`, `hbg_reg_write_field`, plus all exported low-level control functions.
- Dependencies/integration: central inclusion point for MMIO access across the driver; depends on `bitfield.h` and non-atomic 64-bit IO helpers.
- Risks/study notes: `hbg_reg_write_field` performs read-modify-write, so callers implicitly depend on single-writer assumptions for those registers.

## `sources/bpf-next/drivers/net/ethernet/hisilicon/hibmcge/hbg_irq.c`
- Purpose: MSI/MSI-X vector allocation and top-half interrupt dispatch for `hibmcge`.
- Important symbols: `hbg_irqs[]` describes logical interrupt sources, masks, logging/reset policy, and handler callback; `hbg_irq_handle()` disables/acks triggered IRQs, bumps stats, and schedules NAPI or reset work; `hbg_irq_init()` allocates vectors and requests IRQs.
- Dependencies/integration: uses `hbg_hw_irq_*`, reset scheduling from `hbg_main.c`, and ring NAPI structs from `hbg_common.h`; `priv->vectors` becomes the shared interrupt metadata for debugfs/diagnose.
- Risks/study notes: TX/RX “interrupts” are special driver-only mask bits mapped onto separate mask registers in `hbg_hw`; many error IRQs are latched as fatal and only re-enabled manually, so studying `need_reset`/`re_enable` flags is key.

## `sources/bpf-next/drivers/net/ethernet/hisilicon/hibmcge/hbg_irq.h`
- Purpose: IRQ subsystem declaration header.
- Important symbols/config: exports `hbg_irq_init(struct hbg_priv *priv)`.
- Dependencies/integration: used from driver init.
- Risks/study notes: minimal, but marks IRQ setup as a separate subsystem from NAPI/ring init.

## `sources/bpf-next/drivers/net/ethernet/hisilicon/hibmcge/hbg_main.c`
- Purpose: PCI driver entrypoint and netdev control plane for `hibmcge`.
- Important symbols: `hbg_probe()`/`hbg_shutdown()` and module init/exit; netdev ops (`hbg_net_open`, `hbg_net_stop`, MAC/rx-mode/MTU/stats/timeout handlers); `hbg_service_task()` runs delayed reset, NP-link repair, diagnose push, and periodic stats harvesting.
- Dependencies/integration: orchestrates PCI enable/MMIO mapping, `hbg_hw_init`, IRQ/MDIO/txrx/debugfs/ethtool init, MAC filter table management, and reset helper use; installs `NETIF_F_IP_CSUM|NETIF_F_IPV6_CSUM|NETIF_F_RXCSUM`.
- Risks/study notes: MAC filtering policy is purely unicast-table based and falls back to disabling filtering for promiscuous/overflow cases; service work is the main deferred-control hub; `hbg_net_change_mtu()` refuses changes while running, matching hardware reconfiguration constraints.

## `sources/bpf-next/drivers/net/ethernet/hisilicon/hibmcge/hbg_mdio.c`
- Purpose: MDIO bus access, PHY/fixed-PHY hookup, pause autoneg flow control, and MAC/PHY link synchronization for `hibmcge`.
- Important symbols: Clause 22 accessors `hbg_mdio_read22()`/`write22()`, command path `hbg_mdio_cmd_send()`, fixed-PHY fallback for `HBG_NO_PHY`, `hbg_phy_adjust_link()` translating PHY speed to hardware port modes, and `hbg_fix_np_link_fail()` retry logic.
- Dependencies/integration: uses `hbg_hw_adjust_link()`, pause programming, Linux PHY/fixed PHY/MDIO APIs, and register definitions from `hbg_reg.h`; started/stopped from netdev open/stop.
- Risks/study notes: NP-link repair intentionally restarts PHY instead of `phy_reset()`; only one PHY address is unmasked on the bus; `hbg_push_link_status()` in diagnose assumes `priv->mac.phydev` exists, so fixed-PHY path still matters.

## `sources/bpf-next/drivers/net/ethernet/hisilicon/hibmcge/hbg_mdio.h`
- Purpose: MDIO/PHY control declarations.
- Important symbols/config: exports `hbg_mdio_init()`, `hbg_phy_start()`, `hbg_phy_stop()`, and `hbg_fix_np_link_fail()`.
- Dependencies/integration: included by main and service/reset flows.
- Risks/study notes: explicitly separates PHY lifecycle and error repair from core hardware init.

## `sources/bpf-next/drivers/net/ethernet/hisilicon/hibmcge/hbg_reg.h`
- Purpose: register map, bitfields, descriptor layouts, and protocol enums for `hibmcge`.
- Important symbols: all MMIO offsets for spec/MDIO/GMAC/PCU/message windows; interrupt mask bits; `enum hbg_port_mode`; descriptor structs `hbg_tx_desc`/`hbg_rx_desc`; RX parse/error bitfields and packet-type enums.
- Dependencies/integration: foundational ABI/header for every hardware-facing source file; tracepoints decode RX descriptors with these fields.
- Risks/study notes: this is the hardware/software contract; any stats/trace/IRQ/MDIO behavior should be cross-checked here first.

## `sources/bpf-next/drivers/net/ethernet/hisilicon/hibmcge/hbg_trace.h`
- Purpose: tracepoint definition for RX descriptor decode in `hibmcge`.
- Important symbols: `TRACE_EVENT(hbg_rx_desc, ...)` captures descriptor index, packet length, VLAN, parse mode, and L2/L3/L4 error fields with PCI/dev names.
- Dependencies/integration: used by `hbg_txrx.c` with `CREATE_TRACE_POINTS`; relies on descriptor bitfields from `hbg_reg.h`.
- Risks/study notes: trace schema is effectively tooling ABI for ftrace/perf users; useful for validating descriptor parsing without instrumenting datapath code.

## `sources/bpf-next/drivers/net/ethernet/hisilicon/hibmcge/hbg_txrx.c`
- Purpose: main TX/RX datapath for `hibmcge`, including DMA mapping, page-pool-backed RX, TX completion recycling, NAPI pollers, and ring allocation/teardown.
- Important symbols: `hbg_net_start_xmit()` posts one-buffer TX descriptors; `hbg_napi_tx_recycle()` frees completed TX buffers via a writeback state field; `hbg_napi_rx_poll()` syncs RX pages, builds recycled SKBs, validates descriptors, and GROs packets; `hbg_ring_init()`/`hbg_ring_uninit()` allocate coherent rings and NAPI/page-pool state.
- Dependencies/integration: uses `hbg_hw_set_tx_desc()`/`hbg_hw_fill_buffer()`, descriptor definitions, tracepoint `trace_hbg_rx_desc`, netdev queue helpers, and interrupt re-enable from `hbg_hw_irq_enable()`.
- Risks/study notes: memory ordering is explicit around `ntu`/`ntc` and descriptor writeback state; RX ring length is doubled relative to FIFO depth to overlap refill and processing; only simple linear TX is visible here, with checksum offload inferred from SKB headers.

## `sources/bpf-next/drivers/net/ethernet/hisilicon/hibmcge/hbg_txrx.h`
- Purpose: small datapath helper header for frame-length/fifo queries and txrx lifecycle prototypes.
- Important symbols/config: inline `hbg_spec_max_frame_len()`, `hbg_get_spec_fifo_max_num()`, `hbg_fifo_is_full()`, `hbg_get_queue_used_num()`, and exported `hbg_net_start_xmit()`/`hbg_txrx_init()`/`hbg_txrx_uninit()`.
- Dependencies/integration: bridges `hbg_common` device specs with `hbg_hw` fifo reporting.
- Risks/study notes: queue accounting helper uses `READ_ONCE` and modulo arithmetic, so callers should not assume lock-based consistency.

## `sources/bpf-next/drivers/net/ethernet/hisilicon/hip04_eth.c`
- Purpose: platform Ethernet driver for HIP04/HI13X1 GMAC/PPE hardware with mixed RX/TX NAPI cleanup, descriptor rings, coalescing timer, and PHY integration.
- Important symbols: large register/descriptor definitions vary under `CONFIG_HI13X1_GMAC`; `hip04_mac_start_xmit()` posts TX descriptors and uses BQL/coalescing; `hip04_rx_poll()` handles both RX packets and TX reclaim; `hip04_config_fifo()`/`hip04_config_port()` program PPE/GMAC; `hip04_mac_probe()` wires OF resources, syscon, IRQ, PHY, and rings.
- Dependencies/integration: depends on platform resources, syscon/regmap, OF PHY plumbing, hrtimer, and NAPI; single-file standalone driver selected by `HIP04_ETH`.
- Risks/study notes: code has compile-time SoC divergence; TX completion is detected by hardware clearing `send_addr`; RX processing uses preallocated frags and rebuilds SKBs in-place; reset paths (`hip04_timeout_task`) fully stop/open the interface rather than partially recovering.

## `sources/bpf-next/drivers/net/ethernet/hisilicon/hisi_femac.c`
- Purpose: platform Fast Ethernet MAC driver with software circular TX/RX queues backed by simple hardware FIFOs.
- Important symbols: IRQ mask/control helpers; `hisi_femac_xmit_reclaim()` compares hardware TX-in-use count against driver state; `hisi_femac_rx_refill()` and `hisi_femac_rx()` manage RX SKBs; `hisi_femac_port_init()` programs MAC/global filtering and queue depths; probe/open/close suspend-resume paths integrate clocks, resets, and PHY.
- Dependencies/integration: uses platform MMIO, clock/reset control, OF PHY helpers, NAPI, and basic ethtool PHY ops; selected by `HISI_FEMAC`.
- Risks/study notes: queue management uses `CIRC_SPACE`/`CIRC_CNT` without descriptor metadata arrays beyond skb/DMA storage; RX and TX accounting mix netdev stats updates directly; MAC filtering supports a limited number of exact-match unicast/multicast slots and otherwise escalates to broader receive-to-CPU behavior.

## `sources/bpf-next/drivers/net/ethernet/hisilicon/hix5hd2_gmac.c`
- Purpose: platform Gigabit MAC driver for Hix5HD2/related SoCs with four DMA descriptor queues and optional scatter-gather/TSO capability.
- Important symbols: register/descriptor macros for RX/TX BQ/FQ/RQ queues; `hix5hd2_hw_init()`/`hix5hd2_port_enable()` bring up hardware; `hix5hd2_rx_refill()`/`hix5hd2_rx()` and `hix5hd2_xmit_reclaim()`/`hix5hd2_net_xmit()` implement datapath; `hix5hd2_init_hw_desc_queue()` plus optional `hix5hd2_init_sg_desc_queue()` allocate descriptor memory; embedded MDIO bus ops handle PHY access.
- Dependencies/integration: platform driver using clocks, resets, OF MDIO/PHY, NAPI, DMA coherent descriptor rings, and device match data to set `HW_CAP_TSO`; selected by `HIX5HD2_GMAC`.
- Risks/study notes: descriptor/ring pointers are read from hardware registers rather than maintained purely in software; SG mode depends on match-data capability and fills a separate SG descriptor ring; open/close repeatedly connect/disconnect PHY and toggle clocks, so lifecycle sequencing is important.

## `sources/bpf-next/drivers/net/ethernet/hisilicon/hns/Makefile`
- Purpose: build map for legacy Hisilicon HNS framework/drivers.
- Important symbols/config: builds `hnae.o` for `CONFIG_HNS`, multi-object `hns_dsaf.o` for `CONFIG_HNS_DSAF`, and `hns_enet_drv.o` for `CONFIG_HNS_ENET`.
- Dependencies/integration: selected from the parent Hisilicon Makefile/Kconfig; exposes the framework/client split within `hns/`.
- Risks/study notes: no implementation here, but it clarifies that DSAF and ENET are layered atop the common HNS framework rather than standalone drivers.
