# Research: sources/bpf-next/drivers/net/ethernet/cisco/enic/vnic_wq.c

Source group: `group-002442-17ff89554b52`
Grouped report: `Docs/researches/groups/group-002442-17ff89554b52_research.md`

## `sources/bpf-next/drivers/net/ethernet/cisco/enic/vnic_wq.c`
Purpose: generic work queue object implementation: ring allocation, buffer bookkeeping, init/enable/disable/clean primitives, and a special allocator for DEVCMD2.
Important symbols/configuration: `vnic_wq_alloc_bufs()` builds doubly-linked circular `vnic_wq_buf` lists. `enic_wq_devcmd2_alloc()` binds a WQ object directly to `RES_TYPE_DEVCMD2`. `enic_wq_init_start()` programs ring base/size, fetch/posted indices, CQ binding, and error interrupt registers. `vnic_wq_disable()` polls `running` with 10us delays up to 1000 iterations. `vnic_wq_clean()` reclaims used descriptors and resets queue MMIO indices.
Dependencies/integration: shared by ENIC TX data path and `vnic_dev.c` DEVCMD2 transport.
Risks: DEVCMD2 allocation reuses WQ infrastructure but skips buffer-block allocation beyond the ring; callers must understand that difference. Cleanup assumes `vnic_wq_desc_used()` accurately reflects hardware ownership.
Study notes: the dual use for TX data and firmware-command transport is the main architectural point.
