# Research: sources/binutils-gdb/sim/microblaze/microblaze.h

Source group: `group-000628-a6e1cfe9ea0d`
Grouped report: `Docs/researches/groups/group-000628-a6e1cfe9ea0d_research.md`

## `sources/binutils-gdb/sim/microblaze/microblaze.h`
- Purpose: macro layer for field extraction, architectural register aliases, immediate decoding, carry handling, memory access, and common constants used by the MicroBlaze interpreter.
- Important symbols/configuration: `GET_RD/RA/RB`, `IMM` composition logic, `PC/MSR/SP/RETREG` aliases, `MEM_RD_*`/`MEM_WR_*`, carry helpers, delay-slot/branch markers, and constants like `MICROBLAZE_HALT_INST`.
- Dependencies/integration: depends on `opcodes/microblaze-opcm.h` masks and the `CPU` object shape from `microblaze-sim.h`; heavily used inside `interp.c` and likely ISA action expansions.
- Risks/study notes: `IMM` semantics depend on `imm_unsigned` and sticky `IMM_ENABLE`; many instruction handlers rely on these macros’ side effects, so debugging usually requires expanding macro logic mentally.
