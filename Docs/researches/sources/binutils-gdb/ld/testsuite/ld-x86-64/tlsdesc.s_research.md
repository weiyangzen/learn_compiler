# Research: sources/binutils-gdb/ld/testsuite/ld-x86-64/tlsdesc.s

Source group: `group-000507-f31977489f39`
Grouped report: `Docs/researches/groups/group-000507-f31977489f39_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-x86-64/tlsdesc.s`
Purpose: shared-library style TLSDESC corpus covering GD, GD->IE, GD hidden/local/global, LD, IE, direct `%fs` access, and hidden-but-not-local TLS symbols. Depends on companion TLS symbol providers like `tlspic2.s`/`tlslib.s`. Integration role is core TLSDESC relocation and optimization test input. Study note: comments are the best guide to intended linker transformations.
