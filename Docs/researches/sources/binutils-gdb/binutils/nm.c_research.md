# Research: sources/binutils-gdb/binutils/nm.c

Source group: `group-000158-50a33aec1af6`
Grouped report: `Docs/researches/groups/group-000158-50a33aec1af6_research.md`

## `sources/binutils-gdb/binutils/nm.c`
- Purpose: full implementation of GNU `nm`, covering symbol reading, filtering, sorting, formatting, demangling, archive traversal, synthetic symbols, plugin/LTO awareness, and optional line-number lookup.
- Important symbols/config: output vtable `formats[]`; global option flags (`external_only`, `sort_by_size`, `dynamic`, `line_numbers`, `unicode_display`, etc.); symbol wrappers `extended_symbol_info` and `size_sym`; core flows `display_file`, `display_archive`, `display_rel_file`, `filter_symbols`, `sort_symbols_by_size`, `print_symbol`.
- Dependencies: large BFD stack (`bfd.h`, `elf-bfd.h`, COFF headers, ranlib/stab headers), demangler/plugin APIs, `bucomm.h`, `safe-ctype`, `getopt_long`, locale/i18n, and numerous BFD callbacks for minisymbols, sections, relocs, and line info.
- Integration role: canonical symbol-table inspection tool for both objects and archives; adapts output to BSD/SYSV/POSIX/just-symbols styles and supports ELF/COFF-specific size/type enrichments.
- Risks: many global flags make option interactions subtle; sorting-by-size depends on heuristics for formats lacking explicit size metadata; UTF-8 display logic transforms control bytes and uses static buffers; line-number support caches canonical symbols/relocs in `bfd_usrdata`, so lifecycle must match BFD close/free paths.
- Study notes: `SYM_SIZE` prefers ELF `st_size`, then COFF aux function size, then inferred size; undefined symbols are filtered specially in numeric sorts; plugin diagnostics are intentionally rate-limited via `report_plugin_err`.
