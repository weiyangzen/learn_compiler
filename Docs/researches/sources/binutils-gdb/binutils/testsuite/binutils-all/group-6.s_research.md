# Research: sources/binutils-gdb/binutils/testsuite/binutils-all/group-6.s

Source group: `group-000164-22431ecdee3f`
Grouped report: `Docs/researches/groups/group-000164-22431ecdee3f_research.md`

## `sources/binutils-gdb/binutils/testsuite/binutils-all/group-6.s`
Purpose: minimal file mixing ordinary `.text` content with a grouped text section. Key symbols/config: one byte in default `.text`, one byte in `.text.foo,"axG",...,foo,comdat`. Integration: checks that group processing coexists with regular text sections in the same object. Risks/study: no exported symbols; the section layout itself is the test surface.
