## `sources/bpf-next/drivers/net/ethernet/mscc/ocelot_devlink.c`
- Purpose: implements devlink shared-buffer support for Ocelot queue resources by mapping hardware watermarks/reservation tables onto devlink SB pools, per-port pools, and per-TC bindings.
- Important symbols/config: dense index macros (`BUF_*`, `REF_*`, `*_Q_RSRV_*`, `*_P_RSRV_*`, `*_PRIO_SHR_*`, `*_COL_SHR_*`) encode the hardware resource table layout; `ocelot_wm_enc/dec/stat` are exported helpers for watermark encoding and occupancy decoding.
- Dependencies/integration: relies on `ocelot_read_gix/ocelot_write_gix`, `QSYS_RES_CFG/QSYS_RES_STAT`, `ocelot->ops->{wm_enc,wm_dec,wm_stat}`, and Linux `devlink_sb_*` callbacks; `ocelot_net.c` wires these through `ocelot_devlink_ops`.
- Behavior: initialization zeroes all reservations, disables per-TC sharing thresholds, then computes DP0 shared thresholds from `ocelot->pool_size`; setters validate total reservations against ingress/egress pool sizes and roll back on error.
- Risks/study notes: `ocelot_sb_pool_get()` assigns `pool_type` opposite to the file’s own “0 ingress / 1 egress” messages, so pool-index semantics deserve verification; loops use `port <= ocelot->num_phys_ports`, which likely includes a CPU/internal port and affects reservation totals; occupancy snapshot is a stub because hardware lacks atomic snapshots.

## `sources/bpf-next/drivers/net/ethernet/mscc/ocelot_fdma.c`
- Purpose: FDMA-based RX/TX datapath for Ocelot, including descriptor-ring management, NAPI polling, IRQ handling, DMA buffer lifecycle, and frame injection/extraction.
- Important symbols/config: static key `ocelot_fdma_enabled` selects FDMA xmit path; rings use `next_to_use/clean/alloc`; descriptors are `struct ocelot_fdma_dcb`; RX builds skbs from half-page buffers and reuses page halves when possible.
- Dependencies/integration: uses regmap access to FDMA target registers, DMA APIs, NAPI, `ocelot_ifh_set_basic`, `ocelot_xfh_get_*`, `ocelot_ptp_rx_timestamp`, and `ocelot_net.c` for netdev integration/start_xmit selection.
- Behavior: RX poll drains completed DCBs, reconstructs multi-fragment packets via `SOF/EOF`, hands them to `netif_receive_skb`, replenishes buffers, and restarts the RX channel if FDMA stopped on a NULL LLP; TX maps skb data, chains DCBs, cleans completed packets from NAPI, and wakes stopped netdev queues.
- Risks/study notes: `ocelot_fdma_rings_alloc()` replenishes RX using `ocelot_fdma_tx_ring_free(fdma)` rather than RX free space, which looks like a visible size mismatch; `ocelot_fdma_tx_dcb_set_skb()` programs `OCELOT_FDMA_RX_SIZE` into `datal` before patching actual `BLOCKL`, so descriptor length semantics are worth checking; `ocelot_fdma_receive_skb()` rejects `src_port >= num_phys_ports`, making CPU/internal-source frames non-deliverable by this path.

## `sources/bpf-next/drivers/net/ethernet/mscc/ocelot_fdma.h`
- Purpose: FDMA register definitions, descriptor format, ring/buffer structures, and public FDMA entry points.
- Important symbols/config: channel/register macros (`MSCC_FDMA_*`), ring sizes (`RX 512`, `TX 128`), timeout `OCELOT_FDMA_CH_SAFE_TIMEOUT_US`, half-page RX buffer sizing (`OCELOT_FDMA_RX_SIZE`, `OCELOT_FDMA_RXB_SIZE`, `OCELOT_FDMA_SKBFRAG_SIZE`).
- Dependencies/integration: includes `ocelot.h`; exported API is consumed by `ocelot_net.c` and implemented in `ocelot_fdma.c`.
- ABI/tooling notes: `struct ocelot_fdma_dcb` is `__packed` and therefore hardware-facing; `DEFINE_DMA_UNMAP_ADDR` is used in TX buffers for safe unmap bookkeeping.
- Risks/study notes: comments on `struct ocelot_fdma_rx_ring` still say “TX ring description”; sizing macros assume a page can be split into exactly two reusable RX halves.

## `sources/bpf-next/drivers/net/ethernet/mscc/ocelot_flower.c`
- Purpose: parses TC flower rules into Ocelot VCAP/PSFP hardware filters, including action validation, chain/block mapping, and filter add/delete/stats paths.
- Important symbols/config: chain encoding is UAPI via `VCAP_BLOCK`, `VCAP_LOOKUP`, `VCAP_IS1_CHAIN()`, `VCAP_IS2_CHAIN()`, and `OCELOT_PSFP_CHAIN`; dummy filters represent mandatory skeleton GOTOs; lookup/PAG are derived from chain number.
- Dependencies/integration: depends on `ocelot_vcap_filter` infrastructure, policer validation (`ocelot_policer_validate`), optional PSFP ops in `ocelot->ops`, and TC flow dissector/action APIs.
- Behavior: action parser enforces block-specific capabilities (`DROP/TRAP/POLICE/REDIRECT/MIRROR` mainly in IS2, VLAN pop/priority in IS1, VLAN push/mangle in ES0, gate/police in PSFP), records `goto_target`, and validates legal chain transitions; key parser supports a narrow set of dissector keys and rejects many unsupported combinations.
- Risks/study notes: IPv6 address matching is explicitly unsupported; ES0 VLAN rewrite needs a full VLAN key so `ocelot_flower_patch_es0_vlan_modify()` can convert absolute VID to delta; shared filters are allowed only for ingress by expanding `ingress_port_mask`, while ES0 sharing is rejected.

## `sources/bpf-next/drivers/net/ethernet/mscc/ocelot_io.c`
- Purpose: thin regmap-backed register I/O layer for global, indexed, target-specific, and per-port register access, plus regfield/regmap initialization helpers.
- Important symbols/config: `__ocelot_{read,write,rmw}_ix`, `ocelot_port_{readl,writel,rmwl}`, `__ocelot_target_{read,write}_ix`, `ocelot_regfields_init`, `ocelot_regmap_init`.
- Dependencies/integration: relies on `ocelot_reg_to_target_addr`, `ocelot->targets`, `ocelot->map`, Linux regmap/regmap-field, and exported symbols used throughout the driver family.
- Behavior: all helpers derive target/address from encoded register IDs, then delegate to regmap MMIO ops; `ocelot_regfields_init()` converts logical `reg_field` descriptions into per-target regmap fields.
- Risks/study notes: `WARN_ON(!target)` does not abort access, so bad register encodings still fall through to regmap; `ocelot_regmap_config` is a single mutable static whose `.name` is overwritten per resource initialization.

## `sources/bpf-next/drivers/net/ethernet/mscc/ocelot_mm.c`
- Purpose: MAC Merge / frame preemption control plane for TSN-capable Ocelot variants, exposing ethtool MM config/state and reacting to MM status IRQs.
- Important symbols/config: verification-state helpers, per-port `struct ocelot_mm_state`, `QSYS_PREEMPTION_CFG_P_QUEUES`, `DEV_MM_*` status/config fields, QSGMII-at-1G workaround in `ocelot_port_update_active_preemptible_tcs()`.
- Dependencies/integration: uses `fwd_domain_lock`, per-port MM registers via `ocelot_port_readl/rmwl/writel`, global queue config via `ocelot_rmw_rix`, and switch ops `tas_guard_bands_update`.
- Behavior: `ocelot_port_set_mm()` translates ethtool config to hardware bits, updates fragment size, and handles the “disable TX preemption must ACK sticky before clearing tx_enabled” corner case; `ocelot_port_get_mm()` reads live config/state and refreshes sticky-driven status.
- Risks/study notes: active preemptible TCs are deliberately forced to zero unless TX preemption is active and, for QSGMII, link speed is 1G; MM IRQ handling is skipped entirely for ports with `tx_enabled == false`, so the disable-time explicit ACK is critical to avoid storms.

## `sources/bpf-next/drivers/net/ethernet/mscc/ocelot_mrp.c`
- Purpose: Minimal MRP offload support for ring membership/role management using VCAP traps/redirects plus locked MAC entries for MRP test/control multicast addresses.
- Important symbols/config: fixed MRP DMACs, ring partner lookup by `mrp_ring_id`, VCAP cookies `OCELOT_VCAP_IS2_MRP_*`, trap key masks that ignore the last MAC byte to match both test/control classes.
- Dependencies/integration: uses switchdev MRP objects, VCAP filter add/del helpers, `ocelot_trap_add/del`, and MAC table learn/forget helpers.
- Behavior: adding an MRC role learns blackhole MACs, finds the partner ring port, installs a redirect rule for test frames, and traps MRP traffic to CPU; non-MRC with `sw_backup` only installs the trap.
- Risks/study notes: partner discovery assumes exactly one other port shares the same `mrp_ring_id`; MAC cleanup only occurs when no port in the switch still has a nonzero `mrp_ring_id`.

## `sources/bpf-next/drivers/net/ethernet/mscc/ocelot_net.c`
- Purpose: main Linux netdev/switchdev/devlink glue for Ocelot ports: netdevice ops, TC offload dispatch, bridge/LAG integration, VLAN/FDB handling, phylink setup, FDMA xmit selection, and port probe/release.
- Important symbols/config: `ocelot_devlink_ops` forwards SB operations to `ocelot_devlink.c`; `ocelot_port_netdev_ops` defines the per-port netdev behavior; `static_branch_unlikely(&ocelot_fdma_enabled)` selects FDMA TX; notifier blocks handle netdevice and switchdev events.
- Dependencies/integration: ties together nearly every subsystem in this subset: flower/police/MRP/PTP/FDMA/stats/devlink/phylink, plus bridge/LAG switchdev helpers and MAC table workqueue actions.
- Behavior: ingress TC flower and matchall are supported through block callbacks; bridge/LAG membership is mirrored into hardware and switchdev offload state; port probing allocates an Ethernet netdev, learns its MAC in hardware, initializes phylink and optionally FDMA NAPI, then registers the interface.
- Risks/study notes: `ocelot_setup_tc_cls_flower()` rejects all egress flower offload even though `ocelot_flower.c` contains ES0 parsing; `tc_cls_can_offload_and_chain0()` in block setup suggests the netdev path only admits chain 0 despite the richer chain model; `ocelot_port_xmit_fdma()` ignores the return value from `ocelot_fdma_inject_frame()` and always returns `NETDEV_TX_OK`, so busy/error feedback relies entirely on FDMA-internal queue stopping.

## `sources/bpf-next/drivers/net/ethernet/mscc/ocelot_police.c`
- Purpose: translates generic policer configuration into ANA policer register programming and validates TC police actions for hardware offloadability.
- Important symbols/config: mode constants (`POL_MODE_*`), policer index layout (`POL_IX_PORT`, `POL_IX_QUEUE`), fixed `POL_ORDER`, and `qos_policer_conf_set()` conversion rules for kbps/fps and burst units.
- Dependencies/integration: uses ANA policer registers/macros from SoC headers; `ocelot_flower.c` and `ocelot_net.c` call `ocelot_policer_validate()` and per-port policer add/del wrappers.
- Behavior: conversion handles line/data/frame rate modes, optional dual leaky bucket CIR/PIR coupling, discard-on-zero cases, and register limit checks before programming mode/PIR/CIR/state registers.
- Risks/study notes: supported offload is intentionally narrow: exceed must drop, conform must pipe/accept, no peakrate/avrate/overhead/pps; burst limits are hard-clamped to hardware-specific maxima, so user-visible units do not map linearly at extremes.

## `sources/bpf-next/drivers/net/ethernet/mscc/ocelot_police.h`
- Purpose: shared policer API/types for the Ocelot driver.
- Important symbols/config: `enum mscc_qos_rate_mode`, `struct qos_policer_conf`, prototypes for `qos_policer_conf_set()` and `ocelot_policer_validate()`.
- Dependencies/integration: included by flower/net code for police validation and by policing implementation for config structure sharing.
- Study notes: the struct explicitly models dual leaky bucket operation (`dlb`, `cf`, `cir/cbs`, `pir/pbs`), which matches the translation logic in `ocelot_police.c`.

## `sources/bpf-next/drivers/net/ethernet/mscc/ocelot_ptp.c`
- Purpose: PHC/PTP support for Ocelot: time read/set/adjust, perout generation, hardware timestamp trap configuration, TX timestamp skb tracking, and timestamp FIFO draining.
- Important symbols/config: TOD access via `PTP_PIN_CFG` on `TOD_ACC_PIN`; `ocelot_hwstamp_set/get()` maps user hwtstamp config to trap state and per-port `ptp_cmd`; TX clone lifetime is bounded by `OCELOT_PTP_TX_TSTAMP_TIMEOUT`.
- Dependencies/integration: uses PTP core APIs, VCAP trap helpers, port TX path hooks (`ocelot_port_txtstamp_request` called from `ocelot_net.c`), `SYS_PTP_*` FIFO/status registers, and optional TAS clock adjustment hook in `ocelot->ops`.
- Behavior: two-step TX timestamping clones skbs and assigns a small hardware timestamp ID; onestep sync requests are only honored for actual Sync messages, otherwise downgraded to two-step; RX hwtstamp mode is implemented by adding/removing L2/L4 PTP trap rules.
- Risks/study notes: `ocelot_ptp_enable()` supports only `PTP_CLK_REQ_PEROUT`; timestamp matching uses `(port, ts_id, sequenceId)` and aggressively expires stale queued skbs, so lost timestamps are expected/telemetry-backed; TX timestamp reconstruction reads seconds and nanoseconds separately and has wrap-handling logic, making time-width/ordering worth reviewing when debugging edge cases.

## `sources/bpf-next/drivers/net/ethernet/mscc/ocelot_qs.h`
- Purpose: register/mask definitions for queue-system extraction/injection groups and FIFO status words.
- Important symbols/config: extraction sentinels (`XTR_EOF_*`, `XTR_PRUNED`, `XTR_ABORT`, `XTR_ESCAPE`, `XTR_NOT_READY`), `XTR_VALID_BYTES()`, and QS register field macros for XTR/INJ group config, status, and errors.
- Dependencies/integration: included by FDMA code and likely non-DMA injection/extraction code elsewhere in the driver family.
- Risks/study notes: the header begins with `TODO handle BE`, so endianness assumptions are explicitly unresolved in this subset.

## `sources/bpf-next/drivers/net/ethernet/mscc/ocelot_rew.h`
- Purpose: register and bitfield definitions for the REW (rewriter/egress modification) block, including VLAN rewrite, tagging, FCS handling, PCP/DEI QoS mapping, and PTP rewrite controls.
- Important symbols/config: `REW_PORT_VLAN_CFG_*`, `REW_TAG_CFG_*`, `REW_PORT_CFG_*`, `REW_PTP_CFG_*`, and `REW_RED_TAG_CFG_*`.
- Dependencies/integration: consumed by code that programs ES0/rewriter behavior; in this subset it is mainly contextual for flower VLAN push/mangle and PTP rewrite semantics.
- Study notes: this file is pure register metadata; no logic is present, so understanding it depends on cross-reading call sites that choose field values.

## `sources/bpf-next/drivers/net/ethernet/mscc/ocelot_stats.c`
- Purpose: counter infrastructure for Ocelot ports, including hardware stat layout description, periodic polling, wrap handling, ethtool string/export helpers, and aggregation into rtnl/ethtool/MM/PTP statistics.
- Important symbols/config: `enum ocelot_stat`, layout tables `ocelot_stats_layout` and `ocelot_mm_stats_layout`, contiguous-region batching via `struct ocelot_stats_region`, delayed polling work `stats_work`, and dual locks `stat_view_lock`/`stats_lock`.
- Dependencies/integration: uses SYS counter registers, optional `ocelot->ops->update_stats`, per-port `ts_stats` for PTP telemetry, and many ethtool stat families (`pause`, `rmon`, `mac`, `phy`, `mm`, `ts`).
- Behavior: hardware counters are bulk-read per port into temporary region buffers, then folded into 64-bit software counters with 32-bit wrap detection; targeted getters can force a fresh per-port update before populating ethtool structures.
- Risks/study notes: efficient bulking depends on `enum ocelot_stat` staying in the same order as hardware register addresses, and the code emits a WARN if that invariant breaks; `ocelot_port_get_stats64()` reads cached counters only, so rtnl stats can lag until the periodic worker or an explicit stats getter refreshes them.
