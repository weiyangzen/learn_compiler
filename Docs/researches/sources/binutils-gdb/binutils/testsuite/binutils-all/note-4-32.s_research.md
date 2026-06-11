# Research: sources/binutils-gdb/binutils/testsuite/binutils-all/note-4-32.s

Source group: `group-000164-22431ecdee3f`
Grouped report: `Docs/researches/groups/group-000164-22431ecdee3f_research.md`

## `sources/binutils-gdb/binutils/testsuite/binutils-all/note-4-32.s`
Purpose: 32-bit build-attribute range test with nontrivial start symbol math and a nested function subrange. Key symbols/config: `.equiv note_4.s, . + 2`, function `bar`, top-level range `0x100-0x110`, plus an extra attribute record with subrange `0x108-0x10c` for `bar`. Integration: checks whether note consumers honor explicit numeric ranges rather than symbol names alone. Risks/study: the symbolic start is intentionally offset by 2 bytes from the visible text location.
