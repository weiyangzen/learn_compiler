# Research: sources/bpf-next/drivers/infiniband/hw/qedr/qedr.h

Source group: `group-002005-8264556680fa`
Grouped report: `Docs/researches/groups/group-002005-8264556680fa_research.md`

## `sources/bpf-next/drivers/infiniband/hw/qedr/qedr.h`
- **Purpose:** Main private header for QEDR, defining device/object state, queue abstractions, mmap bookkeeping, logging helpers, and container accessors.
- **Important symbols/configuration:** Core structs `qedr_dev`, `qedr_qp`, `qedr_cq`, `qedr_srq`, `qedr_pd`, `qedr_ucontext`, `qedr_mr`, `qedr_userq`, `qedr_user_mmap_entry`; protocol switches `IS_IWARP/IS_ROCE`; capability and queue-size macros such as `QEDR_MAX_SQE`, `QEDR_MAX_RQE`, `QEDR_MAX_CQES`.
- **Dependencies / integration / risks / study notes:** Encodes the internal ABI between `main.c`, verbs code, and CM code, while mirroring firmware-visible objects from QED headers. Study notes: object layout matters because `INIT_RDMA_OBJ_SIZE` and `container_of` assume exact embedding, and many fields are shared across IRQ/process/user paths with spinlocks, xarrays, completions, and `kref`, so lifetime rules are central.
