# Research: sources/binutils-gdb/sim/testsuite/mips/fpu64-ps-sb1.s

Source group: `group-000663-c1fb5c617413`
Grouped report: `Docs/researches/groups/group-000663-c1fb5c617413_research.md`

## `sources/binutils-gdb/sim/testsuite/mips/fpu64-ps-sb1.s`
- Purpose: SB-1-specific paired-single floating-point regression for `div.ps`, `recip.ps`, `rsqrt.ps`, and `sqrt.ps`.
- Important symbols/configuration: local macro `check_ps` extracts upper/lower singles with `cvt.s.pu/pl` and compares against expected constants; sets CP0 Status bits `FR`, `CU1`, and `SBX`.
- Dependencies/integration: uses MIPS [`testutils.inc`] and simulator `setup`/`writemsg` helpers from included files not shown here. Integrates CP0 state, FPU paired-single ops, and pass/fail harness.
- Risks: assumes exact floating-point results for tested constants; if the simulator models approximation differently for reciprocal/rsqrt, this will fail hard.
- Study notes: narrow SB-1 extension coverage layered on top of general paired-single infrastructure.
