# Research: sources/bpf-next/drivers/infiniband/hw/efa/efa_verbs.c

Source group: `group-001978-0f6dd19c8e30`
Grouped report: `Docs/researches/groups/group-001978-0f6dd19c8e30_research.md`

## `sources/bpf-next/drivers/infiniband/hw/efa/efa_verbs.c`
This is the main EFA verbs implementation and the largest policy layer in the subset: it translates RDMA core operations into EFA admin commands and queue-memory setup. Key areas are query paths (`efa_query_device/port/qp/gid/pkey`), resource lifecycle (`efa_alloc_pd`, `efa_create_qp`, `efa_create_user_cq`, `efa_create_ah`), MR registration with inline/continuous/indirect PBL construction, userspace mmap bookkeeping via `rdma_user_mmap_entry`, and hardware/device stats export. Dependencies span `efa_com_cmd.*`, `efa_io_defs.h`, RDMA `umem`/DMA APIs, and Linux memory-management primitives; main risks are subtle cleanup/refcount ordering, PBL chunk chaining correctness, ABI validation of `udata`, and the heavy reliance on exact queue/CQ entry sizes, so the best study path is QP/CQ creation first, then MR/PBL handling.
