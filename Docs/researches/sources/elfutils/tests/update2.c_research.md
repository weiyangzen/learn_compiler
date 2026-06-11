# Research: sources/elfutils/tests/update2.c

Source group: `group-004730-a8730a550c19`
Grouped report: `Docs/researches/groups/group-004730-a8730a550c19_research.md`

## `sources/elfutils/tests/update2.c`
Purpose: extends `update1` by adding a program header and using `elf_update(ELF_C_NULL)` to compute layout before filling `PT_PHDR` fields. Important symbols are `elf32_newphdr`, `elf_flagehdr`, `elf_flagphdr`, `elf32_fsize`, and the computed `e_phoff`-derived `p_offset/p_vaddr/p_paddr`. Integration role is write-path coverage for ELF plus program-header layout; risk is manual header construction with contrived values and duplicated `p_offset` assignment.
