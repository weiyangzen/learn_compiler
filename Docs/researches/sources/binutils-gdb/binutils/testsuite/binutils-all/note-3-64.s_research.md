# Research: sources/binutils-gdb/binutils/testsuite/binutils-all/note-3-64.s

Source group: `group-000164-22431ecdee3f`
Grouped report: `Docs/researches/groups/group-000164-22431ecdee3f_research.md`

## `sources/binutils-gdb/binutils/testsuite/binutils-all/note-3-64.s`
Purpose: 64-bit version of `note-3-32.s`. Key symbols/config: same range/attribute set using `.8byte` bounds, with a slightly different final attribute sequence from the 32-bit file. Integration: validates 64-bit note parsing and output formatting. Risks/study: payload bytes remain opaque; the note framing is what changes materially.
