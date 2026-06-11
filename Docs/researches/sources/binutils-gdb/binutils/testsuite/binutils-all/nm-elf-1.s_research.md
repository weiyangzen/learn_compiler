# Research: sources/binutils-gdb/binutils/testsuite/binutils-all/nm-elf-1.s

Source group: `group-000164-22431ecdee3f`
Grouped report: `Docs/researches/groups/group-000164-22431ecdee3f_research.md`

## `sources/binutils-gdb/binutils/testsuite/binutils-all/nm-elf-1.s`
Purpose: ELF `nm` fixture with explicit function/data sizes. Key symbols/config: `text_symbol1/2/3` each get `.size name, . - name`. Integration: checks whether `nm` or related tools report sizes/ends from ELF metadata rather than COFF conventions. Risks/study: same layout idea as `nm-1.s`, but with stronger size metadata.
