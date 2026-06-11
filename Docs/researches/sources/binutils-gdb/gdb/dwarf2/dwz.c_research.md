# Research: sources/binutils-gdb/gdb/dwarf2/dwz.c

Source group: `group-000297-b183c41e273d`
Grouped report: `Docs/researches/groups/group-000297-b183c41e273d_research.md`

## `sources/binutils-gdb/gdb/dwarf2/dwz.c`
Purpose: locates, validates, opens, and preloads supplementary DWARF (`.dwz`, `.gnu_debugaltlink`, `.debug_sup`) files. Important symbols: `dwz_file::read_string`, `locate_dwz_sections`, `.debug_sup` parser `get_debug_sup_info`, build-id validator `verify_id`, alt-info reader `read_alt_info`, search helper `dwz_search_other_debugdirs`, and main entry `dwz_file::read_dwz_file`. Dependencies: build-id lookup, debuginfod, BFD section IO, section-name tables, path helpers, main-thread enforcement, styled diagnostics. Integration role: augments a `dwarf2_per_bfd` with supplementary debug sections and optional external index-cache resources before later DWARF reads. Risks: external file discovery has multiple fallbacks and strict ID validation; malformed `.debug_sup` throws hard errors; reading is restricted to the main thread because debuginfod/user prompting may occur. Study notes: the DWARF5 `.debug_sup` path differs materially from legacy `.gnu_debugaltlink`, and the code explicitly retries debug-file-directory rewrites for `/.../.dwz/...` paths.
