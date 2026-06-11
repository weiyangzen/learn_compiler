# Research: sources/binutils-gdb/gas/testsuite/gas/s12z/add-imm.s

Source group: `group-000264-572e7110b15a`
Grouped report: `Docs/researches/groups/group-000264-572e7110b15a_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/s12z/add-imm.s`
Purpose: positive immediate-form `add` coverage mirroring `adc-imm.s`. Symbols/config: labeled `start`; same spread across `d0..d7`. Dependencies/integration: immediate encoding by destination width. Risks/study: regression-friendly because values span byte/word/24-bit cases.
