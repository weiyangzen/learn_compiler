# Research: sources/bpf-next/include/uapi/rdma/rvt-abi.h

Source group: `group-003886-a978a0396c70`
Grouped report: `Docs/researches/groups/group-003886-a978a0396c70_research.md`

## `sources/bpf-next/include/uapi/rdma/rvt-abi.h`
RVT ABI defines minimal shared-memory queue layouts for completion queues and receive work queues, plus `rvt_wqe_sge` and an atomic-wrapper macro `RDMA_ATOMIC_UAPI`. It depends on `ib_user_verbs.h` for `ib_uverbs_wc`. Integration role is a compact reusable ABI for RVT-style software/hardware drivers; main risks are flexible-array queue parsing and implicit atomic-access assumptions encoded by wrapper structs rather than explicit synchronization APIs.
