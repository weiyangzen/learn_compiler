# Research: sources/binutils-gdb/ld/testsuite/ld-sh/textrel1.s

Source group: `group-000506-bcb396de227a`
Grouped report: `Docs/researches/groups/group-000506-bcb396de227a_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-sh/textrel1.s`
SH text relocation producer. Function `f` loads literal `.L1`; the pool contains `g - f` and `foo@GOT`, mixing a text-relative expression with GOT relocation in `.text`. Dependencies are companion definition of `g` and linker policy on text relocations. Risk/study: this intentionally places relocatable data in executable text, which is exactly what textrel diagnostics target.
