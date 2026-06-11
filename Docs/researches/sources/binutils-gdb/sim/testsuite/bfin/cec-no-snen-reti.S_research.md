# Research: sources/binutils-gdb/sim/testsuite/bfin/cec-no-snen-reti.S

Source group: `group-000653-dfe520320513`
Grouped report: `Docs/researches/groups/group-000653-dfe520320513_research.md`

## `sources/binutils-gdb/sim/testsuite/bfin/cec-no-snen-reti.S`
Purpose: verify `RETI` LSB behavior when self-nesting (`SNEN`) is disabled. `_ivg11` confirms it is not re-entered despite a pending self-`RAISE`, that `RETI` bit 0 is clear on entry, and that repeated attempts to self-nest do not break masking; `_ivg13` then checks that even manually setting `RETI` bit 0 does not create self-nesting semantics on exit. It integrates as the “SNEN off” counterpart to the self-nesting RETI tests.
