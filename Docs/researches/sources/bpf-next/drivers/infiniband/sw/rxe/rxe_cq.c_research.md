# Research: sources/bpf-next/drivers/infiniband/sw/rxe/rxe_cq.c

Source group: `group-002008-d9f3abeb0040`
Grouped report: `Docs/researches/groups/group-002008-d9f3abeb0040_research.md`

## `sources/bpf-next/drivers/infiniband/sw/rxe/rxe_cq.c`
- Purpose: RXE completion-queue allocation, resize, posting, and cleanup.
- Important symbols: `rxe_cq_from_init()`, `rxe_cq_resize_queue()`, `rxe_cq_post()`, `rxe_cq_cleanup()`.
- Dependencies: RXE queue abstraction, mmap helper `do_mmap_info()` from code outside this subset, CQ lock, and IB CQ event handlers.
- Integration role: common completion sink for requester/completer/receiver paths across RXE.
- Risks: CQ full handling posts `IB_EVENT_CQ_ERR` and stops enqueue. User/kernel CQE layout depends on `cq->is_user` and external queue buffer format.
- Study notes: compare with rdmavt traceable CQ flow; RXE uses its own queue abstraction instead of `rvt_cq_enter()`.
