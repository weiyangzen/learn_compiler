# Research: sources/bpf-next/drivers/infiniband/hw/hfi1/verbs_txreq.h

Source group: `group-001987-379539306561`
Grouped report: `Docs/researches/groups/group-001987-379539306561_research.md`

## `sources/bpf-next/drivers/infiniband/hw/hfi1/verbs_txreq.h`
Purpose: defines `struct verbs_txreq`, the HFI1 verbs-layer transmit request wrapper that bundles SDMA header/request state with RDMA QP/WQE/MR/SGE context.

Important symbols: `get_txreq()` is the fast-path allocator from `dev->verbs_txreq_cache`; it initializes `qp`, `mr`, SDMA engine/send context from `qp->priv`, zeroes `txreq.num_desc`, sets header type, and requires `qp->slock`. `__get_txreq()` is the slow path when cache allocation fails. `get_waiting_verbs_txreq()` and `verbs_txreq_queued()` bridge to `iowait`.

Dependencies: Linux slab allocation, `verbs.h`, `sdma_txreq.h`, and `iowait.h`; relies on `struct hfi1_qp_priv`, `struct sdma_txreq`, and queueing helpers defined elsewhere.

Integration role: this is the allocation/lifetime boundary between InfiniBand verbs send logic and the HFI1 SDMA transmit pipeline.

Risks/study notes: lock discipline matters because the fast path is annotated `__must_hold(&qp->slock)`. Partial init is deliberate; callers must finish descriptor/MR/SGE setup before posting. `num_desc == 0` is used as a state signal.
