# Research: sources/bpf-next/include/uapi/rdma/hns-abi.h

Source group: `group-003886-a978a0396c70`
Grouped report: `Docs/researches/groups/group-003886-a978a0396c70_research.md`

## `sources/bpf-next/include/uapi/rdma/hns-abi.h`
Hisilicon HNS RoCE provider ABI includes create CQ/SRQ/QP payloads, alloc-ucontext/pd responses, AH response, and multiple flag enums for queue features and congestion modes. The file uses `__aligned_u64` extensively for shared buffers and comp-mask/create-flag extensibility for QP creation. Risks are capability flag proliferation, dual request/response flag namespaces, and underdocumented meaning of some feature bits beyond the names.
