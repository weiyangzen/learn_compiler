# Research: sources/binutils-gdb/gas/testsuite/gas/ppc/groupnop.s

Source group: `group-000262-f0c119402536`
Grouped report: `Docs/researches/groups/group-000262-f0c119402536_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/ppc/groupnop.s`
Purpose: alignment-fill test across multiple `.machine` settings. Symbols/config: switches `power9` down to `power5`, each with `nop` then `.p2align 3`. Integration role: checks CPU-dependent choice of groupable/optimized NOP padding. Risks/study: compare emitted filler bytes between machine modes.
