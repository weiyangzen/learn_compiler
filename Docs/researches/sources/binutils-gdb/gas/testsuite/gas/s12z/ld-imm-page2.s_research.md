# Research: sources/binutils-gdb/gas/testsuite/gas/s12z/ld-imm-page2.s

Source group: `group-000264-572e7110b15a`
Grouped report: `Docs/researches/groups/group-000264-572e7110b15a_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/s12z/ld-imm-page2.s`
Purpose: positive immediate `ld s,#imm` coverage, likely for page-2 encodings. Symbols/config: two stack-pointer immediate loads, one negative, one positive. Dependencies/integration: special handling for `s` and alternate opcode page selection. Risks/study: narrow regression.
