# Research: sources/binutils-gdb/binutils/testsuite/binutils-all/group-4.s

Source group: `group-000164-22431ecdee3f`
Grouped report: `Docs/researches/groups/group-000164-22431ecdee3f_research.md`

## `sources/binutils-gdb/binutils/testsuite/binutils-all/group-4.s`
Purpose: COMDAT group variant with no globals exported. Key symbols/config: grouped `.text.foo4` and `.data.foo4` under signature `foo4`, local labels `foo4` and `bar4`. Integration: tests section-group handling when only local labels exist. Risks/study: symbol visibility may affect what downstream tools can report about the group.
