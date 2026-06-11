# Research: sources/binutils-gdb/sim/testsuite/bfin/c_dsp32alu_absabs.s

Source group: `group-000644-5a1863787ef2`
Grouped report: `Docs/researches/groups/group-000644-5a1863787ef2_research.md`

## `sources/binutils-gdb/sim/testsuite/bfin/c_dsp32alu_absabs.s`
Purpose: tests `ABS` with `(V)` modifier, which appears to act on halfword lanes rather than the whole 32-bit signed value. Symbols/config: `Rn = ABS Rm (V)` across several source patterns, then repeated use through different register routes. Dependencies/integration: important variant-specific regression for DSP ALU absolute operations. Risks/study notes: do not read this as the same semantic as plain `ABS`; the checked outputs show lane-oriented behavior.
