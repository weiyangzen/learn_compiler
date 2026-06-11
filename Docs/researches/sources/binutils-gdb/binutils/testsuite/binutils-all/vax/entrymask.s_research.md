# Research: sources/binutils-gdb/binutils/testsuite/binutils-all/vax/entrymask.s

Source group: `group-000164-22431ecdee3f`
Grouped report: `Docs/researches/groups/group-000164-22431ecdee3f_research.md`

## `sources/binutils-gdb/binutils/testsuite/binutils-all/vax/entrymask.s`
Purpose: VAX entry-mask fixture. Key symbols/config: `label1` with raw word `0x0110`, `label2` typed as function with word `0x0224`. Integration: tests VAX disassembly/symbol handling of entry masks and function typing. Risks/study: on VAX, the initial word can be semantically significant for call entry.
