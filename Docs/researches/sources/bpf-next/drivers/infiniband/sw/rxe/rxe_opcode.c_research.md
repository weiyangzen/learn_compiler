# Research: sources/bpf-next/drivers/infiniband/sw/rxe/rxe_opcode.c

Source group: `group-002009-cd26961d9a7c`
Grouped report: `Docs/researches/groups/group-002009-cd26961d9a7c_research.md`

## `sources/bpf-next/drivers/infiniband/sw/rxe/rxe_opcode.c`
- Purpose: Static opcode metadata tables for work requests and wire packet opcodes.
- Important symbols: `rxe_wr_opcode_info[]` maps `IB_WR_*` verbs to per-QP-type capability masks; `rxe_opcode[]` maps wire opcodes to header masks, header lengths, and per-header offsets.
- Dependencies/config: Depends on `rxe_opcode.h`, `rxe_hdr.h`, and RDMA opcode constants from the core stack.
- Integration role: This table drives request packet construction, receive parsing/validation, and opcode sequencing across `rxe_req.c`, `rxe_recv.c`, and `rxe_resp.c`.
- Risks/study notes: Table correctness is ABI-critical. Newer operations like `IB_WR_FLUSH` and `IB_WR_ATOMIC_WRITE` are wired here; any missing/misaligned `mask`/`length`/`offset` entry can break parsing or header construction.
