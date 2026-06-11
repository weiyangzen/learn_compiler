# Research: sources/elfutils/libelf/gelf_getrel.c

Source group: `group-004717-d43b9eec0bb4`
Grouped report: `Docs/researches/groups/group-004717-d43b9eec0bb4_research.md`

## `sources/elfutils/libelf/gelf_getrel.c`
Reads a relocation-without-addend entry from `ELF_T_REL` data. For 32-bit input it reconstructs `r_info` with `GELF_R_INFO(ELF32_R_SYM(...), ELF32_R_TYPE(...))`; for 64-bit input it memcpy-copies the record after bounds checks. Study note: symbol/type packing is the real widening step here, not just field size extension.
