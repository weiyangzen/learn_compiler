# Research: sources/binutils-gdb/gas/testsuite/gas/or1k/reloc-2.s

Source group: `group-000262-f0c119402536`
Grouped report: `Docs/researches/groups/group-000262-f0c119402536_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/or1k/reloc-2.s`
Purpose: negative relocation-context test for store offsets. Symbols/config: `.sw` with many reloc functions in offset position. Integration role: likely checks which reloc modifiers are rejected or specially handled in store-address operands. Risks/study: absence of symbol definitions implies the interest is parser/reloc typing, not linking.
