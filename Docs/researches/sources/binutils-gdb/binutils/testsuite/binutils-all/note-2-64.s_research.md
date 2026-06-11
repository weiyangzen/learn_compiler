# Research: sources/binutils-gdb/binutils/testsuite/binutils-all/note-2-64.s

Source group: `group-000164-22431ecdee3f`
Grouped report: `Docs/researches/groups/group-000164-22431ecdee3f_research.md`

## `sources/binutils-gdb/binutils/testsuite/binutils-all/note-2-64.s`
Purpose: 64-bit-width counterpart to `note-2-32.s`. Key symbols/config: same structure and range concepts, but uses `.8byte` start/end pairs and adds an extra duplicate attribute record in the first note. Integration: checks 64-bit parsing of build-attribute notes and per-range metadata. Risks/study: address-size differences change both note sizes and alignment expectations.
