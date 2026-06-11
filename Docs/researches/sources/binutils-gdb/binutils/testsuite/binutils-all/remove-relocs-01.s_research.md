# Research: sources/binutils-gdb/binutils/testsuite/binutils-all/remove-relocs-01.s

Source group: `group-000164-22431ecdee3f`
Grouped report: `Docs/researches/groups/group-000164-22431ecdee3f_research.md`

## `sources/binutils-gdb/binutils/testsuite/binutils-all/remove-relocs-01.s`
Purpose: relocation-removal fixture with multiple relocation-bearing sections and one pure-data section. Key symbols/config: `.data.relocs.01/.02/.03` each contain address references to undefined `rel_*` symbols; `.data.01` holds constants. Integration: lets tools prove they remove relocations selectively while leaving ordinary data intact. Risks/study: undefined symbols are intentional inputs, not bugs.
