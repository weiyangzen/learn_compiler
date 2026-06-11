# Research: sources/bpf-next/include/uapi/rdma/ocrdma-abi.h

Source group: `group-003886-a978a0396c70`
Grouped report: `Docs/researches/groups/group-003886-a978a0396c70_research.md`

## `sources/bpf-next/include/uapi/rdma/ocrdma-abi.h`
Emulex/ocrdma ABI versioned separately for generic and BE RoCE, with alloc-ucontext/PD, create CQ/QP/SRQ requests and large responses containing page lists, DB page mappings, DPP metadata, firmware version, and various reserved extension slots. Fixed maxima like `MAX_CQ_PAGES` and `MAX_QP_PAGES` shape array sizes. Integration role is detailed queue memory handoff between kernel and userspace; risks are large fixed-size response structs, multiple page-address arrays, and opaque reserved fields intended for future growth.
