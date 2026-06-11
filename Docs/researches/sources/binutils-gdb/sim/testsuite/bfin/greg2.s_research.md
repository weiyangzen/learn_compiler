# Research: sources/binutils-gdb/sim/testsuite/bfin/greg2.s

Source group: `group-000653-dfe520320513`
Grouped report: `Docs/researches/groups/group-000653-dfe520320513_research.md`

## `sources/binutils-gdb/sim/testsuite/bfin/greg2.s`
This is a small general-register/pointer-register transfer test. It loads `R3`, copies it into `P5`, overwrites only `P5.L`, then copies back to `R5` and checks that the high half remained `0x1234`. It covers cross-register-class move semantics and halfword writes.
