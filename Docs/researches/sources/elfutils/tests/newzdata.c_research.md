# Research: sources/elfutils/tests/newzdata.c

Source group: `group-004723-918a61f438c1`
Grouped report: `Docs/researches/groups/group-004723-918a61f438c1_research.md`

## `sources/elfutils/tests/newzdata.c`
Purpose: compressed-section counterpart to `newdata.c`, validating `elf_newdata` interactions after `elf_compress`. Important symbols: `create_elf` appends three data chunks, compresses section 1 with `elf_compress(..., ELFCOMPRESS_ZLIB, ELF_CHF_FORCE)`, marks the section dirty, freezes layout with `ELF_F_LAYOUT`, and writes it; check helpers transparently decompress with `elf_compress(scn, 0, 0)` before validating size/data. Dependencies: `libelf`, `gelf`, compressed-section support, `system.h`. Integration role: regression test for appending to sections that originated compressed, including after `elf_rawdata` and `elf_getdata`. Risks/study notes: decompression mutates in-memory state during validation, later appends are done on descriptors opened read-only, and there is a small bug in `check_section_data` where the second allocation failure checks `e_data == NULL` instead of `d_data == NULL`.
