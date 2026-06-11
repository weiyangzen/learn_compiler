# Research: sources/binutils-gdb/binutils/testsuite/binutils-all/needed-by-reloc.s

Source group: `group-000164-22431ecdee3f`
Grouped report: `Docs/researches/groups/group-000164-22431ecdee3f_research.md`

## `sources/binutils-gdb/binutils/testsuite/binutils-all/needed-by-reloc.s`
Purpose: relocation-retention fixture. Key symbols/config: `.data` contains `.long foo`, and `foo` is defined in `.text` with `.long 1`. Integration: tests that tools preserve symbol/section content needed by a relocation from data to text. Risks/study: minimal but effective because the relocation is unavoidable.
