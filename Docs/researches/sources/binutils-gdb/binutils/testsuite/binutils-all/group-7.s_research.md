# Research: sources/binutils-gdb/binutils/testsuite/binutils-all/group-7.s

Source group: `group-000164-22431ecdee3f`
Grouped report: `Docs/researches/groups/group-000164-22431ecdee3f_research.md`

## `sources/binutils-gdb/binutils/testsuite/binutils-all/group-7.s`
Purpose: COMDAT data-group fixture containing relocatable addresses. Key symbols/config: `.data.foo` contains self-reference `here`; `.data2.foo` contains a null address entry; both belong to COMDAT `foo`. Integration: tests group behavior when relocations exist inside grouped data. Risks/study: the self-pointer makes relocation preservation/formatting the interesting part.
