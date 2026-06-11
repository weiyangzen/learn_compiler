# Research: sources/binutils-gdb/gas/testsuite/gas/sh/arch/sh2a-nofpu-or-sh3-nommu.s

Source group: `group-000265-0464e8f3d6a5`
Grouped report: `Docs/researches/groups/group-000265-0464e8f3d6a5_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/sh/arch/sh2a-nofpu-or-sh3-nommu.s`
- Purpose: acceptance matrix for the union profile `sh2a-nofpu-or-sh3-nommu`, proving the assembler accepts instructions shared by those architectures.
- Important symbols/configuration: label `sh2a_nofpu_or_sh3_nommu:`; only three newly introduced instructions appear here: `pref`, `shad`, and `shld`. Everything else is inherited from `sh` and `sh2`, and the comments preserve the originating architecture tags.
- Dependencies/integration role: same generator pipeline as the other files; this one is especially about architecture-combination logic in opcode tables, not just a single CPU generation.
- Risks/study notes: union-profile files are easy places for accidental over-acceptance. If opcode gating changes in `sh-opc.h`, this file will reflect subtle regressions around cache-control (`pref`) and variable-shift semantics (`shad`/`shld`).
