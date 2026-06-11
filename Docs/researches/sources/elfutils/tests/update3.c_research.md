# Research: sources/elfutils/tests/update3.c

Source group: `group-004730-a8730a550c19`
Grouped report: `Docs/researches/groups/group-004730-a8730a550c19_research.md`

## `sources/elfutils/tests/update3.c`
Purpose: further extends update coverage by creating a `.shstrtab` section using libdwelf string-table helpers. Important symbols are `dwelf_strtab_init`, `dwelf_strtab_add`, `dwelf_strtab_finalize`, `dwelf_strent_off`, `elf_newscn`, and `elf_newdata`; it writes one section table and then frees the allocated string-table buffer after `elf_update`. Integration role is testing libelf/libdwelf cooperation for generating section-header string tables; risk is manual memory ownership around `data->d_buf`, which this test deliberately exercises.
