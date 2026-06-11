# Research: sources/bpf-next/include/rdma/rdmavt_cq.h

Source group: `group-003843-6f20bc42aec9`
Grouped report: `Docs/researches/groups/group-003843-6f20bc42aec9_research.md`

## `sources/bpf-next/include/rdma/rdmavt_cq.h`
- Purpose: rdmavt completion-queue representation and CQ mmap/shared-memory helpers.
- Important symbols: `RVT_CQ_NONE`, `RDMA_READ_UAPI_ATOMIC`, `RDMA_WRITE_UAPI_ATOMIC`, `struct rvt_k_cq_wc`, `struct rvt_cq`, `ibcq_to_rvtcq`, and `rvt_cq_enter`.
- Dependencies: `linux/kthread.h`, `rdma/ib_user_verbs.h`, `rdma/ib_verbs.h`, and `rdma/rvt-abi.h`.
- Integration role: extends `struct ib_cq` with rdmavt-specific queue storage, mmap info, completion tasking, and notification state. The atomic read/write macros show that CQ indices may be shared with userspace.
- Risks: head/tail fields are part of mmap-visible circular buffers, so memory ordering is critical. Incorrect acquire/release use would create user/kernel CQ corruption or lost completions.
- Study notes: focus on how `struct rvt_k_cq_wc` packages indices and `ib_wc` entries into one allocation for mmap exposure.
