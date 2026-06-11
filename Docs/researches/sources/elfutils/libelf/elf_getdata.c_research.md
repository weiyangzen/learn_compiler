# Research: sources/elfutils/libelf/elf_getdata.c

Source group: `group-004716-88a1ba6413a0`
Grouped report: `Docs/researches/groups/group-004716-88a1ba6413a0_research.md`

## `sources/elfutils/libelf/elf_getdata.c`
- Purpose: core lazy-loading and conversion path for section payloads, plus section-type-to-`Elf_Type` classification.
- Important symbols: `shtype_map`, `__libelf_type_aligns`, `__libelf_data_type`, `convert_data`, `__libelf_set_rawdata_wrlock`, `__libelf_set_data_list_rdlock`, `__elf_getdata_rdlock`, `elf_getdata`.
- Dependencies/integration: interacts with shdr getters, `pread_retry`, mmap-backed raw bytes, `__elf_xfctstom`, compression flags, note alignment special-cases, and dirty/list state used by `elf_newdata`, `elf_update`, `elf_strptr`, and compression code.
- Risks/study notes: this file owns the “rawdata vs converted data_list vs user-added data blocks” state machine; alignment clamping for suspicious `sh_addralign` is intentionally forgiving to keep malformed files usable.
