# Research: sources/binutils-gdb/ld/testsuite/ld-mips-elf/reloc-local-overflow.s

Source group: `group-000503-a203966d1cc4`
Grouped report: `Docs/researches/groups/group-000503-a203966d1cc4_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-mips-elf/reloc-local-overflow.s`
Pathological local branch/jump reference: text `j init`, but `init` lives in `.data`. Purpose is provoking relocation/local-overflow diagnostics. Study cross-section control-transfer invalidity.
