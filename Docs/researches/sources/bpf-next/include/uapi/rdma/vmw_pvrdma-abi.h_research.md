# Research: sources/bpf-next/include/uapi/rdma/vmw_pvrdma-abi.h

Source group: `group-003886-a978a0396c70`
Grouped report: `Docs/researches/groups/group-003886-a978a0396c70_research.md`

## `sources/bpf-next/include/uapi/rdma/vmw_pvrdma-abi.h`
VMware PVRDMA ABI exposes ucontext/PD/CQ/SRQ/QP payloads, doorbell/UAR bit definitions, work-request opcodes and completion statuses, address-vector and SGE formats, and the provider’s CQE layout. Important symbols are the `PVRDMA_UAR_*` constants and the queue element header structs that mirror verbs concepts in provider-specific binary form. Integration role is virtualization-friendly RDMA queue/control ABI; risks are precise doorbell bit encoding, many unioned WQE payloads, and close semantic alignment required with generic verbs despite separate provider structs.
