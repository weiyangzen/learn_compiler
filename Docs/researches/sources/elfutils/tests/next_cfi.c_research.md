# Research: sources/elfutils/tests/next_cfi.c

Source group: `group-004723-918a61f438c1`
Grouped report: `Docs/researches/groups/group-004723-918a61f438c1_research.md`

## `sources/elfutils/tests/next_cfi.c`
Purpose: parser test for iterating `.eh_frame`, `.debug_frame`, and `.zdebug_frame` entries with `dwarf_next_cfi`. Important symbols: `handle_section` decompresses GNU or ELF-compressed sections when needed, walks entries by offset, distinguishes CIE vs FDE with `dwarf_cfi_cie_p`, and verifies each FDE’s `CIE_pointer` resolves to an actual CIE entry. Dependencies: `libelf`/`gelf` for section access and decompression, `libdw` CFI iteration, `system.h` `error()`. Integration role: exercises raw frame-section decoding independent of higher-level unwind consumers. Risks/study notes: only `SHT_PROGBITS` frame sections are considered, no argc guard beyond exact single filename, and failures are fatal.
