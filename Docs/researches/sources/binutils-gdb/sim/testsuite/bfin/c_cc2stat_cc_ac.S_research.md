# Research: sources/binutils-gdb/sim/testsuite/bfin/c_cc2stat_cc_ac.S

Source group: `group-000643-c4d1e0e12da2`
Grouped report: `Docs/researches/groups/group-000643-c4d1e0e12da2_research.md`

## `sources/binutils-gdb/sim/testsuite/bfin/c_cc2stat_cc_ac.S`
Purpose: Exhaustive truth-table test for interactions between `CC` and `AC0`, in both directions and with `=`, `|=`, `&=`, `^=` operators. Key items: `test.h` masks `_AC0`, `_CC`, `_SET`, `_UNSET`; `ASTAT` write/readback is central. Integration role: executable truth table for status-bit logic. Risks/study notes: extremely valuable reference for bitwise status-register semantics.
