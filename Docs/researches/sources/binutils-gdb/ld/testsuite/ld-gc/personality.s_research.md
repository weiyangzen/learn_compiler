# Research: sources/binutils-gdb/ld/testsuite/ld-gc/personality.s

Source group: `group-000500-f7538d6fa834`
Grouped report: `Docs/researches/groups/group-000500-f7538d6fa834_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-gc/personality.s`
Purpose: dead functions `loseme`/`loseme2` carry different `.cfi_personality` references, while live `main` does not. It checks that GC drops dead EH/personality references and keeps only live unwind data.
