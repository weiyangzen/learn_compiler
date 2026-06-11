# Research: sources/binutils-gdb/sim/testsuite/or1k/fpu.S

Source group: `group-000665-47126fe1148d`
Grouped report: `Docs/researches/groups/group-000665-47126fe1148d_research.md`

## `sources/binutils-gdb/sim/testsuite/or1k/fpu.S`
- Purpose/config: OR1K single-precision FPU smoke/integration test covering int/float conversion, divide, multiply, remainder, compare-to-flag, and floating-point exception handling. The exception vector patches `lf.div.s` faults by replacing the faulting instruction with `l.nop`.
- Key symbols/deps/integration/risks: uses `SPR_FPCSR` enablement and `REPORT_EXCEPTION`; notable sequence is enabling divide-by-zero trapping before `div0`. This is useful for simulator FPU pipeline/state testing, but exception handling is intentionally crude and not safe for branch-delay-slot scenarios.
