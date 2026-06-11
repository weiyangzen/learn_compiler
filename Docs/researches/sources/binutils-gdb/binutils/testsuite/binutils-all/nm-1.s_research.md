# Research: sources/binutils-gdb/binutils/testsuite/binutils-all/nm-1.s

Source group: `group-000164-22431ecdee3f`
Grouped report: `Docs/researches/groups/group-000164-22431ecdee3f_research.md`

## `sources/binutils-gdb/binutils/testsuite/binutils-all/nm-1.s`
Purpose: baseline ELF symbol-address ordering fixture for `nm`. Key symbols/config: global text symbols `text_symbol1/2/3/end_symbol` laid out at known byte boundaries. Integration: lets `nm` output be checked against increasing addresses and end labels. Risks/study: no `.size` directives, so symbol extent is implicit.
