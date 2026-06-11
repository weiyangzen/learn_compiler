# Research: sources/bpf-next/drivers/infiniband/sw/rxe/rxe_opcode.h

Source group: `group-002009-cd26961d9a7c`
Grouped report: `Docs/researches/groups/group-002009-cd26961d9a7c_research.md`

## `sources/bpf-next/drivers/infiniband/sw/rxe/rxe_opcode.h`
- Purpose: Declares mask enums and metadata structs used to interpret WRs and packet headers.
- Important symbols: `enum rxe_wr_mask`, `enum rxe_hdr_type`, `enum rxe_hdr_mask`, `struct rxe_wr_opcode_info`, `struct rxe_opcode_info`, and `RXE_RDMA_OP_MASK`.
- Dependencies/config: Relies on kernel `BIT()` semantics and RDMA opcode/header conventions.
- Integration role: Shared contract for all code that classifies opcodes, decides legal QP operations, or computes header/payload locations.
- Risks/study notes: Bit positions define protocol semantics across the driver; `RXE_ATOMIC_WRITE_MASK` is intentionally distinct from classic atomic/read/write masks and must be handled everywhere explicitly.
