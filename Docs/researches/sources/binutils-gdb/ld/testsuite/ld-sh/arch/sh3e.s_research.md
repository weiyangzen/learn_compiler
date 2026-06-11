# Research: sources/binutils-gdb/ld/testsuite/ld-sh/arch/sh3e.s

Source group: `group-000505-86663b2a6984`
Grouped report: `Docs/researches/groups/group-000505-86663b2a6984_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-sh/arch/sh3e.s`
- Purpose: generated corpus for `sh3e`, the architecture union that combines SH3 control-state features with SH2E-style floating point.
- Important symbols/configuration: label `sh3e:`; notably, the “introduced” block is empty, so the file’s meaning comes entirely from inherited architecture ancestry listed in the header comments.
- Visible instruction coverage: it inherits SH3 privileged/MMU state (`SSR`, `SPC`, banked regs, `ldtlb`) plus SH2E scalar FPU state and arithmetic (`FPUL`, `FPSCR`, `fmov`, `fadd`, `fdiv`, `ftrc`, etc.), and also carries `fsqrt` through the `arch_sh2a_or_sh3e_up` lineage.
- Dependencies/integration role: this is an inheritance-composition test more than a “new opcode” test. It validates that the architecture graph in the opcode tables produces the right union for SH3E.
- Risks/study notes: empty introduced blocks are easy to misread. Regressions here likely come from ancestor-tag changes, not file-local content. Study it as “`sh3` + `sh2e` + `fsqrt`”.
