# Research: sources/binutils-gdb/gas/testsuite/gas/sh/arch/sh2a-or-sh3e.s

Source group: `group-000265-0464e8f3d6a5`
Grouped report: `Docs/researches/groups/group-000265-0464e8f3d6a5_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/sh/arch/sh2a-or-sh3e.s`
- Purpose: whitelist for the shared profile `sh2a-or-sh3e`, mainly combining integer SH2A/SH3 features with SH-2E single-precision FPU support.
- Important symbols/configuration: label `sh2a_or_sh3e:`; the only newly introduced instruction here is `fsqrt fr1`, while inherited content pulls in SH-2E floating-point register transfers and scalar FP arithmetic (`fadd`, `fdiv`, `fmov`, `ftrc`, `fldi0/1`, `fmac`, etc.) plus `pref`, `shad`, and `shld`.
- Dependencies/integration role: validates that architecture merging keeps the SH-2E FP surface and adds the extra `fsqrt` gate from this combined profile. The inline comments distinguish integer operand classes from FP classes (`F_REG_N`, `FPUL_M`, `FPSCR_N`).
- Risks/study notes: this file is a good reference for the boundary between SH-2E and later FP-capable profiles. Because SH floating instructions often reuse encoding patterns with different register classes, wrong architecture gating is a realistic regression vector.
