# Research: sources/elfutils/tests/newdata.c

Source group: `group-004723-918a61f438c1`
Grouped report: `Docs/researches/groups/group-004723-918a61f438c1_research.md`

## `sources/elfutils/tests/newdata.c`
Purpose: end-to-end test of `elf_newdata` on normal sections across write, reread, raw-read, converted-read, and mmap/non-mmap modes. Important symbols: `create_elf` constructs a minimal ELF and one `SHT_PROGBITS` section; `add_section_data` checks default `Elf_Data` fields, appends bytes, then forces layout recomputation with `elf_update(..., ELF_C_NULL)`; `check_section_size` and `check_section_data` validate logical section growth and chunk iteration. Dependencies: `libelf`, `gelf`, `system.h`, file creation with `DEFFILEMODE`. Integration role: regression coverage for append semantics, section-size updates, and mixed raw/converted data reads before additional appends. Risks/study notes: uses string literal storage as mutable `char *`, opens later rereads with `O_RDONLY` while requesting `ELF_C_RDWR[_MMAP]`, and assumes section index `1` is the data section.
