# Research: sources/binutils-gdb/sim/testsuite/bfin/dbg_tr_simplejp.S

Source group: `group-000653-dfe520320513`
Grouped report: `Docs/researches/groups/group-000653-dfe520320513_research.md`

## `sources/binutils-gdb/sim/testsuite/bfin/dbg_tr_simplejp.S`
Purpose: verify that ordinary short jumps are recorded correctly in the trace buffer. After enabling `TBUFCTL`, the test executes a three-jump chain and then reads back exact source/target PC pairs in reverse order from `TBUF`, checking counts in `TBUFSTAT` along the way. Integration role: simpler trace correctness than the kill tests, but still tightly coupled to instruction addresses and the `.space 0x5e` padding.
