# Research: sources/binutils-gdb/sim/testsuite/bfin/cec-exact-exception.S

Source group: `group-000653-dfe520320513`
Grouped report: `Docs/researches/groups/group-000653-dfe520320513_research.md`

## `sources/binutils-gdb/sim/testsuite/bfin/cec-exact-exception.S`
This is an exact-exception test in operating mode: a user-mode load from `0xffffffff` must abort immediately, leave source registers unchanged, and report `RETX` at the faulting instruction. `_evx` compares `RETX` to `_user_fail`, and also verifies `R0` and `P0` still match their pre-fault copies in `R1`/`P1`. Integration role: simulator CEC exactness for data faults, not just delivery of an exception.
