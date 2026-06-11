# Research: sources/binutils-gdb/gas/testsuite/gas/mt/relocs1.s

Source group: `group-000262-f0c119402536`
Grouped report: `Docs/researches/groups/group-000262-f0c119402536_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/mt/relocs1.s`
Purpose: relocation coverage for the mrisc/mt port, especially nontrivial reloc expressions. Symbols/config: local label delta jump, `%hi16/%lo16` against symbol `d2` and constants, `_start`, `dummy1/2`, data symbol `d1`. Integration role: tests local fixups, PC-relative branch relocation, and split-high/low immediate reloc functions. Risks/study: comments mention BFD relocation logic explicitly; boundary values like `65536` and `$FFFFEEEE` matter.
