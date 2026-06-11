# Research: sources/binutils-gdb/sim/testsuite/bfin/c_dsp32mac_dr_a1a0.s

Source group: `group-000645-8c8841933420`
Grouped report: `Docs/researches/groups/group-000645-8c8841933420_research.md`

## `sources/binutils-gdb/sim/testsuite/bfin/c_dsp32mac_dr_a1a0.s`
- Purpose/integration: Dual-accumulator/dual-half writeback stress test, with one instruction updating `A1` and `A0` and simultaneously writing `R?.H` and `R?.L`; it also snapshots `A1.w`/`A0.w` into pointer regs `P1`-`P5` and `FP`. This is one of the densest side-effect conformance files in the subset.
- Notables/risks/study notes: Important symbols are the paired forms `(A1 ...), (A0 ...)`, plus the use of `P1`-`P5`/`FP` as extra observability points. The main risk is incorrect ordering between accumulator updates and halfword writebacks, because every line has multiple architecturally visible results.
