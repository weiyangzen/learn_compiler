# Research: sources/elfutils/libelf/elf32_updatefile.c

Source group: `group-004716-88a1ba6413a0`
Grouped report: `Docs/researches/groups/group-004716-88a1ba6413a0_research.md`

## `sources/elfutils/libelf/elf32_updatefile.c`
- Purpose: emits modified 32-bit ELF state back to disk, either through an mmap-backed path (`__elf32_updatemmap`) or `pwrite` path (`__elf32_updatefile`), after layout has already been computed.
- Important symbols: `compare_sections`/`sort_sections` order sections by `sh_offset`, `sh_size`, then index; `fill_mmap` and `fill` write `__libelf_fill_byte` into gaps; `__elf_xfctstom[...]` performs host/file byte-order conversion when `change_bo` is set.
- Dependencies/integration: relies on `Elf`, `Elf_Scn`, `Elf_Data_List`, dirty flags, `__elf_getphdrnum_rdlock`, `elf_typesize`, `__libelf_type_align`, `pwrite_retry`, `msync`, and the section/header state assembled by `elf_update` + `elf32_updatenull`.
- Risks/study notes: overlap handling is intentionally permissive and may overwrite earlier section data; many branches depend on subtle ownership rules (`ELF_F_MALLOCED`, copied shdr/data buffers); mmap mode has extra hazards around in-place moves, alignment, and preserving section headers before writes.
