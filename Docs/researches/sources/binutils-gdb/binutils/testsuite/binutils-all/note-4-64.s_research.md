# Research: sources/binutils-gdb/binutils/testsuite/binutils-all/note-4-64.s

Source group: `group-000164-22431ecdee3f`
Grouped report: `Docs/researches/groups/group-000164-22431ecdee3f_research.md`

## `sources/binutils-gdb/binutils/testsuite/binutils-all/note-4-64.s`
Purpose: 64-bit companion to `note-4-32.s`. Key symbols/config: same `note_4.s` offset trick, 64-bit range bounds `0x100-0x120`, function `bar` subrange `0x110-0x120`, and otherwise similar GA payloads. Integration: tests 64-bit handling of nested build-attribute ranges. Risks/study: end addresses are larger because the visible text block is wider in this variant.
