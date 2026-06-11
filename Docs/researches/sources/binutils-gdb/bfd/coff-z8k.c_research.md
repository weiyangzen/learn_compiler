# Research: sources/binutils-gdb/bfd/coff-z8k.c

Source group: `group-000091-d5e6fa957af8`
Grouped report: `Docs/researches/groups/group-000091-d5e6fa957af8_research.md`

## `sources/binutils-gdb/bfd/coff-z8k.c`
- Purpose: BFD backend for Zilog Z8000 COFF, with custom relocation emit/apply logic for immediate fields and several branch/displacement encodings.
- Important symbols/configuration: Individual static `reloc_howto_type` objects (`r_imm32`, `r_imm4l`, `r_da`, `r_jr`, `r_disp7`, `r_callr`, `r_rel16`) keep the backend simple; `rtype2howto` and the lookup functions map among file reloc types, BFD codes, and names; `extra_case` implements relocation application, including 23-bit address repacking inside `R_IMM32` and branch-range validation for `JR`, `DISP7`, `CALLR`, and `REL16`.
- Dependencies: Uses `coff/z8k.h`, generic COFF relocation16 helpers, and `coffcode.h`.
- Integration role: Similar to the Z80 backend, it plugs custom relocation materialization into the generic COFF framework and exports a big-endian target via `CREATE_BIG_COFF_TARGET_VEC`.
- Risks: Several relocations encode halfword-addressed branch deltas; overflow checks depend on exact parity/range tests. `R_IMM32` changes behavior depending on whether the symbol’s section has flags, so section metadata directly affects encoded value layout.
- Study notes: The file is compact; focus on `extra_case` because it documents the architecture’s executable encoding rules better than the `HOWTO` records alone.
