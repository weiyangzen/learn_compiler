# Research: sources/elfutils/libelf/elf32_updatenull.c

Source group: `group-004716-88a1ba6413a0`
Grouped report: `Docs/researches/groups/group-004716-88a1ba6413a0_research.md`

## `sources/elfutils/libelf/elf32_updatenull.c`
- Purpose: recomputes canonical ELF layout and metadata without writing anything, returning final file size for 32-bit objects via `__elf32_updatenull_wrlock`.
- Important symbols: `default_ehdr` normalizes ELF ident/version/class/data fields and sets `change_bop`; section iteration fixes `sh_entsize`, `sh_addralign`, `d_off`, `sh_offset`, `sh_size`, and extended-count encodings (`e_shnum == 0`, section 0 `sh_size`).
- Dependencies/integration: uses `elf-knowledge.h` (`SH_ENTSIZE_HASH`), `update_if_changed`, `elf_typesize`, `__libelf_set_rawdata_wrlock`, `__elf_getdata_rdlock`, `__elfw2(...get*hdr_wrlock)` helpers, and `ELF_F_LAYOUT` to switch between caller-specified and library-generated layout.
- Risks/study notes: this is the layout authority for later write paths, so any bug here propagates to both mmap and file writes; compressed-section handling forces `sh_addralign` to `ELF_T_CHDR` alignment; validation is strict unless `ELF_F_PERMISSIVE` is set.
