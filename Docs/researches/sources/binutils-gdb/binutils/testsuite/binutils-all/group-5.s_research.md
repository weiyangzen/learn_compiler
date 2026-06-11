# Research: sources/binutils-gdb/binutils/testsuite/binutils-all/group-5.s

Source group: `group-000164-22431ecdee3f`
Grouped report: `Docs/researches/groups/group-000164-22431ecdee3f_research.md`

## `sources/binutils-gdb/binutils/testsuite/binutils-all/group-5.s`
Purpose: COMDAT group with a deliberately droppable extra section. Key symbols/config: `foo` in `.text.foo`, `bar` in `.data.foo`, and `.dropme,"G",%progbits,foo_group,comdat` containing `2`. Integration: likely exercises section selection/removal within a group. Risks/study: `.dropme` has only group semantics, no alloc/write/exec flags.
