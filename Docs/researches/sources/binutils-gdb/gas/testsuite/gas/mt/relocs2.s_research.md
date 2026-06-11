# Research: sources/binutils-gdb/gas/testsuite/gas/mt/relocs2.s

Source group: `group-000262-f0c119402536`
Grouped report: `Docs/researches/groups/group-000262-f0c119402536_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/mt/relocs2.s`
Purpose: companion data file to satisfy cross-file relocation cases from `relocs1.s`. Symbols/config: globals `d2`, `d3`, `.org $e0`, `.space $100`. Integration role: creates symbol placement near chosen offsets so linker/BFD relocation code sees interesting distances. Risks/study: file is about layout engineering more than instruction syntax.
