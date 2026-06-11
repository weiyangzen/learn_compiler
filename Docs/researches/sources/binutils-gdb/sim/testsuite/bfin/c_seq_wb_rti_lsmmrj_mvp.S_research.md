# Research: sources/binutils-gdb/sim/testsuite/bfin/c_seq_wb_rti_lsmmrj_mvp.S

Source group: `group-000653-dfe520320513`
Grouped report: `Docs/researches/groups/group-000653-dfe520320513_research.md`

## `sources/binutils-gdb/sim/testsuite/bfin/c_seq_wb_rti_lsmmrj_mvp.S`
Purpose: operating-environment sequencer regression for RTI plus load/store, MMR access, short jumps, register moves, and `(R7:0)` push/pop multiple writeback ordering. Key symbols are the full EVT table setup in `BOOT`, the supervisor/user transition via `RETI`/`RTI`, `BEGIN`’s staged `RAISE` sequence, and handlers that mutate `I0`-`I3` while the mainline checks data/stack/MMR side effects with `CHECKREG`. Dependencies are the Blackfin test harness includes (`test.h`, `testutils.inc`, `std.inc`, `selfcheck.inc`, `gen_int.inc`, `symtable.inc`); integration-wise this is a broad simulator test for precise state restoration across asynchronous control transfers. Risks/study notes: it is tightly coupled to MMR addresses (`EVT*`, `EVT_OVERRIDE`), supervisor-mode stack handling, and contains dead-looking handler tails after `RTI` that appear intentional as “killed instruction” coverage.
