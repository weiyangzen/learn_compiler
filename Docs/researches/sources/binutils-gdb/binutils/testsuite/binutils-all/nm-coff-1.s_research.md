# Research: sources/binutils-gdb/binutils/testsuite/binutils-all/nm-coff-1.s

Source group: `group-000164-22431ecdee3f`
Grouped report: `Docs/researches/groups/group-000164-22431ecdee3f_research.md`

## `sources/binutils-gdb/binutils/testsuite/binutils-all/nm-coff-1.s`
Purpose: COFF `nm` fixture using `.def` records to mark function ends. Key symbols/config: macro `ENDFN` emits external function storage class and `C_EFCN` terminator entries for each `text_symbol*`. Integration: tests COFF symbol-table interpretation of function boundaries. Risks/study: metadata lives in `.def` records, not ELF-style `.size`.
