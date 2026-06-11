# Research: sources/binutils-gdb/sim/testsuite/bfin/lp1.s

Source group: `group-000654-f4c68232966d`
Grouped report: `Docs/researches/groups/group-000654-f4c68232966d_research.md`

## `sources/binutils-gdb/sim/testsuite/bfin/lp1.s`
Early-exit hardware-loop test: inside `LSETUP (xxx, yyy) LC0=P0`, `R1` increments until `CC` becomes true at `R1 == 3`, then the loop-end slot branches to `zzz`. Symbols are sparse (`xxx`, `yyy`, `zzz`, `CC`), and the final `DBGA` confirms the branch can escape the loop after three trips rather than running all ten. It integrates as a branch-at-loop-end correctness check with very little noise.
