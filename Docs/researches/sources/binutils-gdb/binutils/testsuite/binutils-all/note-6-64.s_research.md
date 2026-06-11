# Research: sources/binutils-gdb/binutils/testsuite/binutils-all/note-6-64.s

Source group: `group-000164-22431ecdee3f`
Grouped report: `Docs/researches/groups/group-000164-22431ecdee3f_research.md`

## `sources/binutils-gdb/binutils/testsuite/binutils-all/note-6-64.s`
Purpose: 64-bit counterpart to `note-6-32.s`. Key symbols/config: same overlapping range layout using `.8byte` bounds and the same mixed `0x100`/`0x101` note classes. Integration: validates 64-bit range handling for overlapping build attributes. Risks/study: identical conceptual test, different width/alignment.
