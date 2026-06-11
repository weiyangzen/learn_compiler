# Research: sources/bpf-next/drivers/infiniband/core/uverbs_std_types_cq.c

Source group: `group-001970-fafb697e9dbe`
Grouped report: `Docs/researches/groups/group-001970-fafb697e9dbe_research.md`

## `sources/bpf-next/drivers/infiniband/core/uverbs_std_types_cq.c`
- Purpose: implements CQ create/destroy ioctl methods, including completion-channel binding, async-event binding, and optional user memory / dma-buf backed CQ buffers.
- Important symbols: `uverbs_free_cq()` destroys the CQ then releases completion/async event state; `UVERBS_METHOD_CQ_CREATE` parses `cqe`, `comp_vector`, flags, optional completion channel/event FD, and optional `BUFFER_VA` or `BUFFER_FD+OFFSET+LENGTH`; it calls either `create_user_cq` or `create_cq`; `UVERBS_METHOD_CQ_DESTROY` returns event counters.
- Dependencies/config: depends on device ops `create_cq`/`create_user_cq`/`destroy_cq`, `ib_umem_get()`, `ib_umem_dmabuf_get_pinned()`, `rdma_restrack`, and `ib_uverbs_comp_handler` / `ib_uverbs_cq_event_handler`.
- Integration role: one of the central queueing object implementations; QP/WQ/SRQ paths later consume CQ objects by handle.
- Risks: mutually exclusive buffer modes are strictly enforced; completion channel refcounting and async event file refcounting must unwind correctly on every error path; the comment notes legacy drivers may overwrite `cq->umem`, so ownership assumptions are delicate.
- Study notes: this file shows how optional modern attributes are layered onto a legacy object while keeping old driver hooks working.
