# Research: sources/bpf-next/drivers/infiniband/hw/mthca/mthca_srq.c

Source group: `group-002003-ea9d4fa4ae75`
Grouped report: `Docs/researches/groups/group-002003-ea9d4fa4ae75_research.md`

## `sources/bpf-next/drivers/infiniband/hw/mthca/mthca_srq.c`
- Purpose: implements shared receive queue allocation, context programming, modify/query, posting, event handling, and teardown for both Tavor and Arbel.
- Important symbols: hardware contexts `mthca_tavor_srq_context` and `mthca_arbel_srq_context`; free-list helper `wqe_to_link()` reuses `next_seg.imm`; `mthca_alloc_srq`, `mthca_free_srq`, `mthca_modify_srq`, `mthca_query_srq`, `mthca_*_post_srq_recv`, `mthca_free_srq_wqe`.
- Dependencies: allocator/table infrastructure, memfree doorbells, mailbox commands (`SW2HW_SRQ`, `HW2SW_SRQ`, `QUERY_SRQ`, `ARM_SRQ`), buffer allocator, and WQE definitions.
- Integration role: exposed through provider SRQ ops only when `MTHCA_FLAG_SRQ` is enabled.
- Risks: free-list correctness is critical; it uses an in-WQE link field that must survive posting/completion semantics. Arbel/Tavor again differ materially in queue shape and doorbell behavior.
- Study notes: memfree/Arbel rounds `max_wr + 1` to a power of two, while Tavor only adds one; reported `max_wr` is always `srq->max - 1`, reflecting the internal sentinel slot.
