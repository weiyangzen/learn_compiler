# Research: sources/bpf-next/include/rdma/tid_rdma_defs.h

Source group: `group-003844-b870df8b1ad6`
Grouped report: `Docs/researches/groups/group-003844-b870df8b1ad6_research.md`

## `sources/bpf-next/include/rdma/tid_rdma_defs.h`
- Purpose: wire-format definitions for Intel TID RDMA request/response/data/ack headers and the corresponding opcode space.
- Important symbols: packed protocol structs like `tid_rdma_read_req`, `tid_rdma_write_resp`, and `tid_rdma_ack`; `IB_OPCODE_TID_RDMA` base plus derived opcode enum entries; work-request aliases `IB_WR_TID_RDMA_WRITE` and `IB_WR_TID_RDMA_READ`.
- Dependencies/integration: reuses `ib_pack.h` types like `struct ib_reth`; intended for low-level drivers that encode/decode these custom verbs packets.
- Risks: fields mix `__le32` and `__be32`, so endianness handling is easy to get wrong; reserved words imply strict ABI layout expectations.
- Study notes: this header is purely format/spec glue. The derived `IB_OPCODE(TID_RDMA, ...)` values matter when matching packet opcodes against generic verbs logic.
