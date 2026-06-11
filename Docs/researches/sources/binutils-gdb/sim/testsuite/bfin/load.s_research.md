# Research: sources/binutils-gdb/sim/testsuite/bfin/load.s

Source group: `group-000654-f4c68232966d`
Grouped report: `Docs/researches/groups/group-000654-f4c68232966d_research.md`

## `sources/binutils-gdb/sim/testsuite/bfin/load.s`
ISA load-immediate and pointer-register load regression built around macros `load32`, `load32p`, `load16z`, `load16zp`, `load16x`, and `loadinc`; it covers 32-bit immediates, zero/sign-extended halfword loads, many pointer/DAG register classes, post-increment addressing, and a small accumulator-half move sequence at the end. Dependencies are mostly `testutils.inc` macros such as `imm32`, `loadsym`, `fail`, and `pass`, plus the local `_buf` storage. Its integration role is broad decode/writeback coverage for load forms, while the main risks are host-conditional coverage gaps (`BFIN_HOST`) and macro-local clobbers like `R0` inside `loadinc`.
