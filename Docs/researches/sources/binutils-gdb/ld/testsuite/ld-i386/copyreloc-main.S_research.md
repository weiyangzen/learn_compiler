# Research: sources/binutils-gdb/ld/testsuite/ld-i386/copyreloc-main.S

Source group: `group-000500-f7538d6fa834`
Grouped report: `Docs/researches/groups/group-000500-f7538d6fa834_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-i386/copyreloc-main.S`
Purpose: PIE-like `main` reads `a_glob@GOTOFF` via GOT-based PC thunk and returns nonzero if not 2. It validates copy-reloc or direct-access handling for data exported from a DSO.
