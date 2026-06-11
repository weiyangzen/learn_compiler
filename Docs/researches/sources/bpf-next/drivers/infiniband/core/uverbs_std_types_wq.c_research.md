# Research: sources/bpf-next/drivers/infiniband/core/uverbs_std_types_wq.c

Source group: `group-001970-fafb697e9dbe`
Grouped report: `Docs/researches/groups/group-001970-fafb697e9dbe_research.md`

## `sources/bpf-next/drivers/infiniband/core/uverbs_std_types_wq.c`
- Purpose: work-queue create/destroy implementation, currently restricted here to receive WQs.
- Important symbols: `uverbs_free_wq()` destroys the WQ and releases async-event state; `UVERBS_METHOD_WQ_CREATE` parses flags, sizes, user handle, type, optional CQ/event FD, calls `ops.create_wq`, initializes backpointers/usecounts, and returns negotiated limits and WQ number; `WQ_DESTROY` returns event count.
- Dependencies/config: depends on PD/CQ/ASYNC_EVENT objects and device `create_wq`/`destroy_wq` support; accepted flag mask includes CVLAN stripping, scatter FCS, delay drop, and PCI write end padding.
- Integration role: standard object tree for WQs, which can participate in more advanced receive-side steering / indirection setups.
- Risks: only `IB_WQT_RQ` is accepted; CQ is declared optional at the UAPI level, so driver expectations matter; manual refcounting on PD/CQ must align with destroy behavior elsewhere.
- Study notes: pairs naturally with CQ and QP files when mapping queueing object relationships.
