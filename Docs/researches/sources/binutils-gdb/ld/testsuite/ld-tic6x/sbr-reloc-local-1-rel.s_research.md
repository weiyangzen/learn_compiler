# Research: sources/binutils-gdb/ld/testsuite/ld-tic6x/sbr-reloc-local-1-rel.s

Source group: `group-000506-bcb396de227a`
Grouped report: `Docs/researches/groups/group-000506-bcb396de227a_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-tic6x/sbr-reloc-local-1-rel.s`
Reduced local small-data relocation test for labels `a`..`d` of decreasing size. It exercises `ldw/ldh/ldb` plus `$dpr_byte/$dpr_hword/$dpr_word` without high-half splits. Integration is local small-data relocation resolution. Study note: mixed object sizes probe scaling of each relocation class.
