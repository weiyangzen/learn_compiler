# Research: sources/binutils-gdb/binutils/testsuite/binutils-all/note-2-32.s

Source group: `group-000164-22431ecdee3f`
Grouped report: `Docs/researches/groups/group-000164-22431ecdee3f_research.md`

## `sources/binutils-gdb/binutils/testsuite/binutils-all/note-2-32.s`
Purpose: 32-bit `.gnu.build.attributes` note fixture over multiple code ranges. Key symbols/config: visible text labels `note1.s`, `note2.s`, `note3.s`, function `func1`, and several `GA$...` note records covering ranges `0x100-0x104`, `0x104-0x108`, and `0x108-0x10b`, plus compiler strings and feature records. Integration: tests decoding and range association of build attributes in 32-bit form. Risks/study: the note payload format is hand-encoded and range-sensitive.
