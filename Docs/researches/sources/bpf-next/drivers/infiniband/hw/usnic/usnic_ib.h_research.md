# Research: sources/bpf-next/drivers/infiniband/hw/usnic/usnic_ib.h

Source group: `group-002006-7fc7acca3f78`
Grouped report: `Docs/researches/groups/group-002006-7fc7acca3f78_research.md`

## `sources/bpf-next/drivers/infiniband/hw/usnic/usnic_ib.h`
Purpose: core usNIC RDMA driver types. Important symbols: wrappers for `ib_ucontext`, `ib_pd`, `ib_cq`, `ib_mr`, PF device state (`usnic_ib_dev`), and VF state (`usnic_ib_vf`), plus conversion helpers like `to_usdev`, `to_upd`, `to_umr`. Dependencies/integration: central shared header across verbs, main, sysfs, QP-group, and UIOM code. Risks/study notes: PF-wide locking is split between `usdev_lock` and per-VF `lock`; `usnic_ib_share_vf` and resource counters indicate multi-QP sharing policy is central to correctness.
