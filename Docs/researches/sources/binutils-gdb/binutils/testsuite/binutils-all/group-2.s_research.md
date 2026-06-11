# Research: sources/binutils-gdb/binutils/testsuite/binutils-all/group-2.s

Source group: `group-000164-22431ecdee3f`
Grouped report: `Docs/researches/groups/group-000164-22431ecdee3f_research.md`

## `sources/binutils-gdb/binutils/testsuite/binutils-all/group-2.s`
Purpose: COMDAT section-group fixture with text and data members keyed by `.text.foo`. Key symbols/config: `.text.foo,"axG",...,comdat` defining `foo2`; `.data.bar,"awG",...,comdat` defining `bar2`, both sharing the same group signature `.text.foo`. Integration: tests ELF group membership and COMDAT co-selection across sections. Risks/study: group signature is a section name, not the symbol names.
