# Research: sources/binutils-gdb/libiberty/simple-object.c

Source group: `group-000526-de8a07417ae4`
Grouped report: `Docs/researches/groups/group-000526-de8a07417ae4_research.md`

## `sources/binutils-gdb/libiberty/simple-object.c`
- Purpose: format-agnostic façade for opening object files, enumerating sections, copying LTO debug sections, and creating/writing minimal object containers.
- Important symbols/config: `format_functions[]` orders backend probing as ELF, Mach-O, COFF, XCOFF; core APIs are `simple_object_start_read`, `simple_object_find_sections`, `simple_object_find_section`, `simple_object_fetch_attributes`, `simple_object_start_write`, `simple_object_write_create_section`, `simple_object_write_add_data`, and `simple_object_copy_lto_debug_sections`.
- Dependencies/integration: depends on every backend vtable plus `simple-object-common.h`; `simple_object_internal_read`/`write` centralize `lseek` + `read`/`write` error handling.
- Risks/study notes: all I/O is positional and repeated `lseek`-based, which is simple but not optimized; `simple_object_copy_lto_debug_sections` opens destination with mode `00777`; LTO-section selection/renaming is string-pattern-based in `handle_lto_debug_sections`, so behavior is intentionally convention-driven rather than schema-driven.
