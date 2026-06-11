# Research: sources/binutils-gdb/sim/testsuite/pru/loop-imm.s

Source group: `group-000666-1e3020b4e28f`
Grouped report: `Docs/researches/groups/group-000666-1e3020b4e28f_research.md`

## `sources/binutils-gdb/sim/testsuite/pru/loop-imm.s`
Purpose: checks PRU `loop` using an immediate trip count. The body proves that the looped instructions run 10 times while surrounding instructions run once, with `r25`, `r26`, and `r27` acting as counters. Risk is scope: it tests normal positive immediate counts only.
