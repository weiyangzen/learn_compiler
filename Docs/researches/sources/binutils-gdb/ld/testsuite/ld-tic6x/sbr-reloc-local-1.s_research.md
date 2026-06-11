# Research: sources/binutils-gdb/ld/testsuite/ld-tic6x/sbr-reloc-local-1.s

Source group: `group-000506-bcb396de227a`
Grouped report: `Docs/researches/groups/group-000506-bcb396de227a_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-tic6x/sbr-reloc-local-1.s`
Full local small-data relocation variant, adding `mvkh` forms. Purpose is testing all split/immediate DPR relocations on local symbols. Integration matches the global full variant but without external binding. Risk/study: local symbol layout determines all final offsets, so this is a pure linker arithmetic test.
