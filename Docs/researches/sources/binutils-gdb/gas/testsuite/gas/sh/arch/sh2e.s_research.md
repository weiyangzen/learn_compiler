# Research: sources/binutils-gdb/gas/testsuite/gas/sh/arch/sh2e.s

Source group: `group-000265-0464e8f3d6a5`
Grouped report: `Docs/researches/groups/group-000265-0464e8f3d6a5_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/sh/arch/sh2e.s`
- Purpose: acceptance file for SH-2E, the scalar floating-point extension on top of SH-2.
- Important symbols/configuration: label `sh2e:`; new instructions cover FP control register moves (`FPUL`, `FPSCR`) and scalar FP ops over `fr*`: `fabs`, `fadd`, `fcmp/*`, `fdiv`, `fldi0/1`, `flds`, `float`, `fmac`, `fmov(.s)`, `fmul`, `fneg`, `fsts`, `fsub`, `ftrc`.
- Dependencies/integration role: provides the FP-capable ancestor used later by combined SH2A/SH4 profile tests. The file still inherits all SH and SH-2 integer instructions, so it checks coexistence of FP and classic integer encodings.
- Risks/study notes: several instructions appear in both generic and suffixed forms (`fmov` and `fmov.s`) with identical encodings in comments, so mnemonic alias handling is part of what this test freezes. This is the cleanest single-file starting point for studying SH scalar FP support.
