# Research: sources/binutils-gdb/ld/testsuite/ld-tic6x/sbr-reloc-global-rel.s

Source group: `group-000506-bcb396de227a`
Grouped report: `Docs/researches/groups/group-000506-bcb396de227a_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-tic6x/sbr-reloc-global-rel.s`
Reduced C6x small-data/base-relative relocation corpus for global symbols. It uses `ldw/ldh/ldb *+b14(...)`, `$dpr_byte`, `$dpr_hword`, `$dpr_word`, but omits high-half forms found in the full variant. Integration is linker handling of small-data relocations in a relative/reduced context. Study note: symbol names again encode edge-case ranges.
