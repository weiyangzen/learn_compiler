# Research: sources/bpf-next/include/uapi/rdma/mthca-abi.h

Source group: `group-003886-a978a0396c70`
Grouped report: `Docs/researches/groups/group-003886-a978a0396c70_research.md`

## `sources/bpf-next/include/uapi/rdma/mthca-abi.h`
Old Mellanox mthca ABI with small ucontext/PD responses, optional MR DMA-sync attribute, and CQ/SRQ/QP create payloads carrying lkeys and doorbell page/index info. The file explicitly warns about cross-arch packing and avoids native pointers. Integration role is legacy provider-private setup data for verbs consumers; risk is mostly historical ABI preservation with minimal room for extension.
