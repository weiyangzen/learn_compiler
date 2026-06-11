# Research: sources/elfutils/libelf/gelf_update_verdef.c

Source group: `group-004717-d43b9eec0bb4`
Grouped report: `Docs/researches/groups/group-004717-d43b9eec0bb4_research.md`

## `sources/elfutils/libelf/gelf_update_verdef.c`
Writes a `GElf_Verdef` record at a byte offset into `ELF_T_VDEF` data. Structure is identical to `gelf_update_verdaux`: bounds check, type validation, locked memcpy, dirty flag. Study note: none of these offset-based version writers validate graph consistency (`*_next`, `*_aux` chains).
