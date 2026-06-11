# Research: sources/binutils-gdb/ld/testsuite/ld-elf/preinit.c

Source group: `group-000500-f7538d6fa834`
Grouped report: `Docs/researches/groups/group-000500-f7538d6fa834_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-elf/preinit.c`
Purpose: defines three preinit callbacks in `.preinit_array` and a no-op `main`. It depends on loader startup order; study how ld preserves preinit array layout/alignment in the final ELF.
