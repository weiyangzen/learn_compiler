# Research: sources/binutils-gdb/gas/testsuite/gas/ppc/prefix-reloc.s

Source group: `group-000262-f0c119402536`
Grouped report: `Docs/researches/groups/group-000262-f0c119402536_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/ppc/prefix-reloc.s`
Purpose: relocation coverage for prefixed PPC instructions. Symbols/config: `ext@ha/@l`, `@pcrel`, `@got@pcrel`, `@plt@pcrel`, local label `0:` and comment about required alignment nop. Integration role: tests reloc typing and location-counter behavior when prefixed instructions force alignment padding. Risks/study: the `ext-.` case is intentionally sensitive to inserted nop placement.
