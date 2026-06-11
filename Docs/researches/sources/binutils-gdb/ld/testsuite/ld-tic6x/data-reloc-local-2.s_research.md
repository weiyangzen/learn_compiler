# Research: sources/binutils-gdb/ld/testsuite/ld-tic6x/data-reloc-local-2.s

Source group: `group-000506-bcb396de227a`
Grouped report: `Docs/researches/groups/group-000506-bcb396de227a_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-tic6x/data-reloc-local-2.s`
Expanded local data relocation test with labels `c` and `d`, including `.word`, `.short`, and `.byte` self/cross references. Purpose is checking how local references of different sizes are encoded. Risk/study: half/byte local relocations are more sensitive to truncation.
