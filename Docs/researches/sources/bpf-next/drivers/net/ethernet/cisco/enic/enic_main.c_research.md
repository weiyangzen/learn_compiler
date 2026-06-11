# Research: sources/bpf-next/drivers/net/ethernet/cisco/enic/enic_main.c

Source group: `group-002441-33bb8b2ca13a`
Grouped report: `Docs/researches/groups/group-002441-33bb8b2ca13a_research.md`

## `sources/bpf-next/drivers/net/ethernet/cisco/enic/enic_main.c`
- Purpose: primary PCI/netdev implementation for Cisco VIC ENIC, including PCI probe/remove, interrupt mode selection, queue/NAPI orchestration, TX descriptor construction, RX/TX polling, link/MTU/notification handling, RSS/VXLAN setup, SR-IOV/dynamic-vNIC handling, and reset recovery.
- Important symbols/config: device IDs for PF/VF/dynamic variants; adaptive interrupt moderation tables (`mod_table`, `mod_range`); dual `net_device_ops` tables for normal vs dynamic/SR-IOV VF behavior; large `enic_probe()` and `enic_dev_init()` pipelines that wire PCI resources, vNIC registration, interrupt mode, queues, NAPI, work items, features, and registration.
- Data path/integration: `enic_hard_start_xmit()` selects WQ by queue mapping, linearizes overly fragmented non-TSO packets, then delegates to `enic_queue_wq_skb*()` helpers for checksum/TSO/encap/VLAN descriptor construction; polling paths call hidden `enic_wq_cq_service()`, `enic_rq_cq_service()`, and `vnic_rq_fill()`; interrupts are split across INTx/MSI/MSI-X models with dedicated notify/error handlers.
- Feature surface: supports RSS, per-queue NAPI, page-pool RX, checksum offload, TSO, VXLAN tunnel offload with port programming, VLAN filtering/rewrite, RFS acceleration, SR-IOV VF port-profile operations, and dynamic-vNIC MTU/MAC semantics.
- Control/recovery: periodic `notify_timer` and notify interrupts call `enic_notify_check()` to refresh message level, MTU, and carrier state; reset work (`enic_reset`, `enic_tx_hang_reset`) quiesces external API users via `enic_api_busy`, rebuilds vNIC resources, reapplies RSS/VLAN/CQ settings, and reopens the device.
- Risks/study notes: this file is the concurrency center, with multiple lock domains (`devcmd_lock`, per-WQ locks, RFS lock, RTNL, NAPI context); resource/error unwinding in probe/open/stop is deep; many essential operations delegate to hidden `vnic_*`, `enic_rq_*`, and `enic_wq_*` helpers, so this file is best studied alongside those implementations.
