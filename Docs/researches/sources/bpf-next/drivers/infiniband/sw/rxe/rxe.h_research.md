# Research: sources/bpf-next/drivers/infiniband/sw/rxe/rxe.h

Source group: `group-002008-d9f3abeb0040`
Grouped report: `Docs/researches/groups/group-002008-d9f3abeb0040_research.md`

## `sources/bpf-next/drivers/infiniband/sw/rxe/rxe.h`
- Purpose: top-level RXE public/local header with logging macros, ABI version, and a few exported helpers.
- Important symbols: `RXE_UVERBS_ABI_VERSION`, `RXE_ROCE_V2_SPORT`, extensive `rxe_dbg_*` / `rxe_err_*` / `rxe_info_*` macros, `rxe_get_dev_from_net()`.
- Dependencies: pulls in core IB/RDMA headers plus many RXE local headers.
- Integration role: shared include for most RXE files; centralizes logging format and external helper declarations.
- Risks: comments note ABI version 1 vs 2 layout differences on 32-bit, while Kconfig limits RXE to 64-bit here.
- Study notes: useful orientation for RXE object naming (`to_rdev`, `to_rqp`, etc. come from other headers not shown here).
