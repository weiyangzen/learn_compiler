# Research: sources/bpf-next/drivers/infiniband/core/restrack.c

Source group: `group-001968-79ad5ce4f072`
Grouped report: `Docs/researches/groups/group-001968-79ad5ce4f072_research.md`

## `sources/bpf-next/drivers/infiniband/core/restrack.c`
Purpose: per-device RDMA resource tracking database for user/kernel-visible resources such as PDs, CQs, QPs, MRs, contexts, counters, and SRQs.

- Important symbols: `rdma_restrack_init()`, `rdma_restrack_clean()`, `rdma_restrack_add()`, `rdma_restrack_del()`, `rdma_restrack_count()`, `rdma_restrack_get_byid()`, `rdma_restrack_set_name()`, `rdma_restrack_parent_name()`, `rdma_restrack_new()`.
- Data model: each `ib_device` gets `RDMA_RESTRACK_MAX` roots, each with an `xarray`. Entries carry `kref`, completion, type, ID, and task/kernel-name provenance. Special ID rules exist for QPs and counters.
- Dependencies: `rdma_restrack_entry` embedded in tracked objects, XArray, task refcounting, and type-specific `container_of()` conversions in `res_to_dev()`.
- Integration role: provides generic visibility/accounting hooks for object creation/deletion and lets higher layers query resources by type/ID or count them.
- Risks: `res_to_dev()` must match every supported `rdma_restrack_type`; incorrect embedding/layout would mis-cast objects. `rdma_restrack_del()` waits for final `put`, so external users must release refs promptly.
- Study notes: QPs use QPN-based IDs, with SMI/GSI encoding port into high bits; driver-defined QPs are marked `RESTRACK_DD` and can be hidden from aggregate counts.
