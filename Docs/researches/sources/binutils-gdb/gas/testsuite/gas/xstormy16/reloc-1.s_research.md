# Research: sources/binutils-gdb/gas/testsuite/gas/xstormy16/reloc-1.s

Source group: `group-000271-82d7ef63ab5c`
Grouped report: `Docs/researches/groups/group-000271-82d7ef63ab5c_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/xstormy16/reloc-1.s`
Purpose: relocation/data-directive coverage for xstormy16. Important symbols: `.hword/.word/.byte` references to `global`, `dglobal`, `dwglobal`, addends and differences like `global-.`; `dwglobal` is weak. Dependencies/integration: exercises reloc generation across widths, symbol binding kinds, and arithmetic expressions. Risks/study: useful ABI-focused file for relocation width/truncation behavior.
