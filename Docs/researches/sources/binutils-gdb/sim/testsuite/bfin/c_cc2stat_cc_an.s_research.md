# Research: sources/binutils-gdb/sim/testsuite/bfin/c_cc2stat_cc_an.s

Source group: `group-000643-c4d1e0e12da2`
Grouped report: `Docs/researches/groups/group-000643-c4d1e0e12da2_research.md`

## `sources/binutils-gdb/sim/testsuite/bfin/c_cc2stat_cc_an.s`
Purpose: Same truth-table style test for `CC` and `AN`. Key items: raw hex `ASTAT` values `0x00/0x02/0x20/0x22` and bidirectional `CC`/`AN` logic operators. Integration role: condition/status bit transfer semantics. Risks/study notes: unlike some `test.h`-based files, this one encodes bit positions directly.
