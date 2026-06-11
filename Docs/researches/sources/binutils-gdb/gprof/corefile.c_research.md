# Research: sources/binutils-gdb/gprof/corefile.c

Source group: `group-000453-e643c65a5217`
Grouped report: `Docs/researches/groups/group-000453-e643c65a5217_research.md`

## `sources/binutils-gdb/gprof/corefile.c`
Purpose: loads the profiled executable via BFD, discovers `.text`, imports symbols/debug info, optionally reads an external symbol table or function-mapping file, and creates the internal symbol table used by profile analysis.

Important symbols: globals `core_bfd`, `core_debug_bfd`, `core_text_sect`, `core_text_space`, `offset_to_code`, `symbol_map`, `symbol_map_count`; key entry points are `core_init`, `core_get_text_space`, `core_create_function_syms`, `core_create_line_syms`, `core_create_syms_from`, and `find_call`. `open_separated_debug_file` follows `.gnu_debuglink`, `.gnu_debugaltlink`, and build-id links, then uses the debug BFD for symtab/line lookup.

Dependencies/integration: tightly coupled to BFD (`bfd_openr`, `bfd_canonicalize_symtab`, `bfd_find_nearest_line`, arch/flavour queries), `symtab`, `source`, `hist`, and arch-specific scanners (`i386_find_call`, `mips_find_call`, etc.). `core_create_line_syms` depends on histogram ordering hint `gmon_histograms_first` to limit address scanning.

Risks/study notes: parsing of mapping and external symbol files is permissive but line-oriented and fragile; malformed input exits immediately. `read_function_mappings` sets `is_first` before `qsort`, so “first symbol in file” depends on original file order and remains attached after name sort. Line-level symbol generation can be expensive because it may walk the full text range at instruction granularity.
