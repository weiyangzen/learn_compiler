# Research: sources/bpf-next/include/uapi/rdma/cxgb4-abi.h

Source group: `group-003886-a978a0396c70`
Grouped report: `Docs/researches/groups/group-003886-a978a0396c70_research.md`

## `sources/bpf-next/include/uapi/rdma/cxgb4-abi.h`
Chelsio cxgb4 userspace ABI exposes compact create/alloc responses for CQ/QP/SRQ/ucontext/PD plus feature flags like `C4IW_64B_CQE` and `C4IW_QPF_*`. The file emphasizes 32/64-bit identical packing and uses `__aligned_u64` instead of pointers. Its integration role is provider-private payload appended to generic uverbs commands; risks are binary layout drift and consumers assuming more semantics than the few exposed flags actually guarantee.
