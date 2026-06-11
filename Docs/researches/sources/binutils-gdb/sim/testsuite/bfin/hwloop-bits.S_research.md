# Research: sources/binutils-gdb/sim/testsuite/bfin/hwloop-bits.S

Source group: `group-000653-dfe520320513`
Grouped report: `Docs/researches/groups/group-000653-dfe520320513_research.md`

## `sources/binutils-gdb/sim/testsuite/bfin/hwloop-bits.S`
Purpose: verify how hardware loop registers’ low bits behave across privilege transitions. The macro `check_hwloop_regs` checks both loop banks, and the test proves `LT` clears LSB on load, `LB` retains LSB until lowering to user mode, user mode sees cleared `LB` LSBs, and a later exception re-establishes supervisor-visible bits as specified. Integration role: privilege-sensitive hardware loop metadata handling.
