# Research: sources/bpf-next/include/uapi/rdma/irdma-abi.h

Source group: `group-003886-a978a0396c70`
Grouped report: `Docs/researches/groups/group-003886-a978a0396c70_research.md`

## `sources/bpf-next/include/uapi/rdma/irdma-abi.h`
Intel iRDMA ABI version 5 preserves compatibility with older i40iw user/kernel combinations while adding feature negotiation via `feature_flags` and `comp_mask`. Important structs are alloc-ucontext request/response, create/resize CQ/SRQ/QP payloads, memory registration request metadata, and modify-QP response fields for push WQE doorbells. Integration role is a transitional provider ABI across hardware generations; main risks are compatibility layering, many size/limit fields that must match mmaped queue formats, and feature bits changing interpretation of queue sizing.
