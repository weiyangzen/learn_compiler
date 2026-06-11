# Research: sources/bpf-next/drivers/infiniband/hw/qedr/verbs.h

Source group: `group-002006-7fc7acca3f78`
Grouped report: `Docs/researches/groups/group-002006-7fc7acca3f78_research.md`

## `sources/bpf-next/drivers/infiniband/hw/qedr/verbs.h`
Purpose: public prototype surface for the QEDR verbs implementation. Important symbols: declarations for all core callbacks (`query_*`, `alloc_*`, `create_*`, `destroy_*`, `post_*`, `poll_cq`, `process_mad`, `qedr_port_immutable`). Dependencies/integration: consumed by the driver’s registration code and any internal modules wiring `ib_device_ops`. Risks/study notes: this header is thin, so behavior must be learned from `verbs.c`; API shape shows the driver implements a near-complete RDMA verbs set, unlike the lighter usNIC driver.
