# Research: sources/elfutils/libdwfl/link_map.c

Source group: `group-004713-abaacb9cd237`
Grouped report: `Docs/researches/groups/group-004713-abaacb9cd237_research.md`

## `sources/elfutils/libdwfl/link_map.c`
- Purpose: discover loaded modules by following the runtime linker’s `r_debug` / `link_map` structures, using auxv, process memory, and fallback reads from module files.
- Important symbols/config: `dwfl_link_map_report`, `auxv_format_probe`, `integrated_memory_callback`, `report_r_debug`, `consider_executable`, `find_executable`, `MAX_PT_LOAD`.
- Dependencies: raw memory callback API, module/segment lookup (`dwfl_addrsegment`, `dwfl_module_address_section`), libelf phdr/dynamic parsing, sysroot/openat2 support, build-id helpers.
- Integration role: fills DWFL’s module map from live/core runtime state, especially when `/proc/maps` or PT_LOAD scanning alone is insufficient to recover shared libraries accurately.
- Risks/study notes: lots of endian/class translation paths and truncated-memory recovery logic; several fallbacks depend on executable availability; loop protection for `link_map` traversal is heuristic (`lookup_elts * MAX_PT_LOAD`), not structural.
