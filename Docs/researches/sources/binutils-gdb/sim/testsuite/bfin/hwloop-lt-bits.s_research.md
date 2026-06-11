# Research: sources/binutils-gdb/sim/testsuite/bfin/hwloop-lt-bits.s

Source group: `group-000653-dfe520320513`
Grouped report: `Docs/researches/groups/group-000653-dfe520320513_research.md`

## `sources/binutils-gdb/sim/testsuite/bfin/hwloop-lt-bits.s`
This is the smallest hardware-loop bit test: writing `LT0` or `LT1` must clear bit 0. It loads `0xaaaa5555`, clears a copy locally, writes the raw value into both LT registers, and verifies both read back with LSB cleared. Integration role: one-rule regression for LT write semantics.
