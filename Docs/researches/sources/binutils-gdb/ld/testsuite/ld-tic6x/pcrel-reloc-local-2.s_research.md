# Research: sources/binutils-gdb/ld/testsuite/ld-tic6x/pcrel-reloc-local-2.s

Source group: `group-000506-bcb396de227a`
Grouped report: `Docs/researches/groups/group-000506-bcb396de227a_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-tic6x/pcrel-reloc-local-2.s`
Second local PC-relative relocation test, same instructions but different ordering/reference pattern to labels `f3` and `f4`. Purpose is varying branch direction and layout. Integration remains branch/addkpc relocation handling. Study note: comparing local-1 and local-2 helps isolate forward/backward effects.
