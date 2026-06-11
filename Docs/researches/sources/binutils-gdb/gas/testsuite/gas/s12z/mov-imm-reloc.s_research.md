# Research: sources/binutils-gdb/gas/testsuite/gas/s12z/mov-imm-reloc.s

Source group: `group-000264-572e7110b15a`
Grouped report: `Docs/researches/groups/group-000264-572e7110b15a_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/s12z/mov-imm-reloc.s`
Purpose: relocation-focused regression for immediate-to-memory `mov` with external symbol addends. Symbols/config: `.extern xxx`; `mov.p/w/l #xxx+N,(0,s)`. Dependencies/integration: relocation generation for different operand widths. Risks/study: important ABI/object-format test more than parser test.
