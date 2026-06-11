# Research: sources/binutils-gdb/gas/testsuite/gas/d30v/bittest.s

Source group: `group-000223-30a8f31132f2`
Grouped report: `Docs/researches/groups/group-000223-30a8f31132f2_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/d30v/bittest.s`
Purpose: D30V packing-rule test that bit operations (`BCLR/BNOT/BSET/BTST`) should not be placed in the IU unless explicitly requested, where warnings are expected. It mixes these ops with `nop`, `moddec`, and `joinll`. Integration role: target-specific functional-unit legality diagnostics.
