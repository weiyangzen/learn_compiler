# Research: sources/bpf-next/drivers/infiniband/hw/hfi1/verbs_txreq.c

Source group: `group-001986-ddc6f067156c`
Grouped report: `Docs/researches/groups/group-001986-ddc6f067156c_research.md`

## `sources/bpf-next/drivers/infiniband/hw/hfi1/verbs_txreq.c`
- Purpose: manages allocation, cleanup, and waiter wakeups for `verbs_txreq` objects used by the kernel verbs send path.
- Important symbols: `hfi1_put_txreq()`, `__get_txreq()`, `verbs_txreq_init()`, `verbs_txreq_exit()`, and the slab-cache name length `TXREQ_LEN`.
- Dependencies: `hfi.h`, `verbs_txreq.h`, `qp.h`, `trace.h`, SDMA cleanup, MR reference management, and the device-wide `txwait` seqlock/list in `struct hfi1_ibdev`.
- Integration role: a small but central resource manager beneath `get_txreq()`/send code in UC/UD/RC paths; also wakes the next QP blocked on txreq memory when one is returned.
- Risks/study notes: wait-list manipulation spans seqlock-protected fast paths plus QP reference pinning via `rvt_get_qp()`. `hfi1_put_txreq()` performs both DMA cleanup and waiter wakeup, so callers must not touch `tx` after return.
