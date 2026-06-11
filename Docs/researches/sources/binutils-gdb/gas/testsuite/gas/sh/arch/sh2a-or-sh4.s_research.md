# Research: sources/binutils-gdb/gas/testsuite/gas/sh/arch/sh2a-or-sh4.s

Source group: `group-000265-0464e8f3d6a5`
Grouped report: `Docs/researches/groups/group-000265-0464e8f3d6a5_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/sh/arch/sh2a-or-sh4.s`
- Purpose: generated test for the SH-2A-or-SH-4 profile, focused on double-precision / extended FP capabilities on top of the shared integer base.
- Important symbols/configuration: label `sh2a_or_sh4:`; newly introduced instructions are double-precision and extended-register forms like `fabs dr2`, `fadd dr4,dr2`, `fmov xd4,xd2`, `fmov.d`, `fcnvds`, `fcnvsd`, `fschg`, `fsqrt dr2`, and `ftrc dr2,FPUL`. Comments use `D_REG_*` and `DX_REG_*` to expose the widened register classes.
- Dependencies/integration role: complements `sh2a-or-sh3e.s` by testing the richer SH-4-style FP model while inheriting the same integer and SH-2E scalar FP baseline.
- Risks/study notes: this file mixes several FP register namespaces that are easy to mis-gate in opcode tables. It is also a useful study artifact for seeing where scalar `fr*` support ends and `dr*` / `xd*` encodings begin.
