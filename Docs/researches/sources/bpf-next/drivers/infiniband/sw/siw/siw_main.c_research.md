# Research: sources/bpf-next/drivers/infiniband/sw/siw/siw_main.c

Source group: `group-002010-9cd0e45cd8ea`
Grouped report: `Docs/researches/groups/group-002010-9cd0e45cd8ea_research.md`

## `sources/bpf-next/drivers/infiniband/sw/siw/siw_main.c`
- Purpose: module entry/exit and device registration layer for SoftiWARP. It binds SIW to netdevices, publishes `ib_device_ops`, initializes CM/TX infrastructure, and manages per-CPU TX thread assignment.
- Important symbols/configuration: module-level booleans (`zcopy_tx`, `try_gso`, `loopback_enabled`, `mpa_crc_required`, `mpa_crc_strict`, `siw_tcp_nagle`, `peer_to_peer`) act as global policy knobs; `siw_get_tx_cpu()`/`siw_put_tx_cpu()` implement NUMA-aware QP-to-TX-thread placement.
- Dependencies/integration: integrates with netdevice notifier, RDMA link ops (`siw_newlink`), RDMA core device registration, and TX/CM subsystems from other SIW files.
- Risks: attach/init error unwinding is multi-stage; TX CPU selection depends on thread availability and online CPU topology. `try_gso`/CRC/Nagle globals affect protocol behavior across the whole driver.
- Study notes: this file is the top-level wiring diagram. The `siw_device_ops` table is the fastest way to locate verbs/CM entry points across the subset.
