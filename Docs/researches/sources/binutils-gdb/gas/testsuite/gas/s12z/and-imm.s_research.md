# Research: sources/binutils-gdb/gas/testsuite/gas/s12z/and-imm.s

Source group: `group-000264-572e7110b15a`
Grouped report: `Docs/researches/groups/group-000264-572e7110b15a_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/s12z/and-imm.s`
Purpose: positive immediate-form `and` coverage, including large signed/unsigned constants. Symbols/config: labeled `start`; uses byte/word/32-bit-like immediates. Dependencies/integration: immediate parser and width-specific encoding. Risks/study: large negative constant on `d7` is a good sign-extension edge.
