# Research: sources/binutils-gdb/sim/testsuite/bfin/loop_snafu.s

Source group: `group-000654-f4c68232966d`
Grouped report: `Docs/researches/groups/group-000654-f4c68232966d_research.md`

## `sources/binutils-gdb/sim/testsuite/bfin/loop_snafu.s`
Tight hardware-loop regression for a jump-to-loop-end corner case: `LSETUP (lstart, lend) LC0=p1` runs ten iterations even though the body contains `jump lend`. Symbols are minimal (`lstart`, `lend`, `LC0`, `DBGA`), and the final check `r7.l == 10` proves the loop counter and exit semantics are not broken by the internal jump. Integration role is loop-control correctness in the simulator; the useful study note is that it isolates control-flow behavior without memory side effects.
