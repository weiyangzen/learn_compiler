# Research: sources/bpf-next/drivers/infiniband/core/uverbs_std_types_srq.c

Source group: `group-001970-fafb697e9dbe`
Grouped report: `Docs/researches/groups/group-001970-fafb697e9dbe_research.md`

## `sources/bpf-next/drivers/infiniband/core/uverbs_std_types_srq.c`
- Purpose: SRQ create/destroy implementation for basic, XRC, and tag-matching SRQs.
- Important symbols: `uverbs_free_srq()` destroys SRQ, conditionally drops XRCD refs, and releases async-event state; `UVERBS_METHOD_SRQ_CREATE` parses limits, user handle, SRQ type, optional CQ/XRCD/tag-count attrs, binds an async event FD, and calls `ib_create_srq_user`; `SRQ_DESTROY` returns event count.
- Dependencies/config: depends on PD and optional CQ/XRCD/ASYNC_EVENT objects; uses `ib_srq_has_cq()` and device support behind `ib_create_srq_user`.
- Integration role: provides receive-queue sharing objects consumed by QP creation.
- Risks: type-specific attr requirements are strict; XRC paths manually maintain `uxrcd->refcnt`; unwind logic must release event-file refs and XRCD refs consistently.
- Study notes: smaller than QP creation but structurally similar; good file for understanding how uverbs encodes sum-type creation APIs.
