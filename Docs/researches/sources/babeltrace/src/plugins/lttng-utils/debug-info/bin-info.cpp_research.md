# Research: sources/babeltrace/src/plugins/lttng-utils/debug-info/bin-info.cpp

Source group: `group-000035-9448c09a59f9`
Grouped report: `Docs/researches/groups/group-000035-9448c09a59f9_research.md`

## `sources/babeltrace/src/plugins/lttng-utils/debug-info/bin-info.cpp`
- Purpose: resolves executable/shared-object debug information from ELF/DWARF, build IDs, and GNU debug links, then answers function-name, source-location, and binary-offset queries for instruction pointers.
- Important symbols/config: `bin_info_set_elf_file()` lazily opens ELF via the FD cache; `bin_info_set_dwarf_info*()` tries in-file DWARF, then `.build-id`, then `.gnu_debuglink`; `bin_info_lookup_function_name()` prefers DWARF and falls back to ELF symbols; PIC handling normalizes queried addresses relative to `low_addr`.
- Dependencies/integration: built on libelf/libdw plus local wrappers in `dwarf.hpp`, CRC checking from `crc32.h`, and cached file descriptors from `fd-cache`; consumed by the debug-info filter to populate enriched event fields.
- Risks/study notes: many lookups are linear scans over ELF sections, symbol tables, CUs, and DIEs, so runtime depends on higher-level IP caching; `bin_info_set_dwarf_info_from_path()` calls both `dwarf_end(dwarf_info)` and `g_free(dwarf_info)` on error, which looks allocator-incorrect; build-ID mismatch hard-fails later lookups, preventing fallback to whatever is present on disk.
