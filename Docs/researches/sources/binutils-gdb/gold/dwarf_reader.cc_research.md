# Research: sources/binutils-gdb/gold/dwarf_reader.cc

Source group: `group-000431-4553018970ce`
Grouped report: `Docs/researches/groups/group-000431-4553018970ce_research.md`

## `sources/binutils-gdb/gold/dwarf_reader.cc`
- Purpose: implements a substantial DWARF reader stack for abbreviations, reloc-aware DIE parsing, range-list parsing, pubnames/pubtypes parsing, and `.debug_line` addr2line mapping.
- Important symbols:
  - `Sized_elf_reloc_mapper`: resolves relocation targets to section index plus offset/value using object symbol tables.
  - `Dwarf_abbrev_table`: lazy abbrev decoding with small-code direct table and hash fallback.
  - `Dwarf_ranges_table`: reads `.debug_ranges` / `.debug_rnglists`, handles relocations, incremental-link offset correction, and DWARF v5 entry forms.
  - `Dwarf_pubnames_table`: reads `.debug_pubnames` / `.debug_pubtypes`, including GNU-style variants.
  - `Dwarf_die`: parses and caches DIE attributes, supports many DWARF forms, sibling/child traversal, name/linkage-name/specification/origin caching.
  - `Dwarf_info_reader::parse()` and `do_parse<...>()`: top-level CU/TU parser with decompression, relocation setup, unit-header decoding, abbrev-table selection, and callback hooks.
  - `Sized_dwarf_line_info`: parses `.debug_line` headers/tables/opcodes and builds per-section offset-to-line maps; `Dwarf_line_info::one_addr2line(...)` adds a small global cache.
- Dependencies: `elfcpp_swap.h`, `dwarf.h`, `object.h`, `reloc.h`, `int_encoding.h`, `compressed_output.h`, `debug.h`, standard algorithms/containers, and many object APIs such as decompression and relocation scanning.
- Integration role: provides the linker/debug-info machinery needed for DWARF-aware tasks such as reading debug metadata and resolving addresses back to source locations.
- Risks:
  - This code assumes many binary-format details; malformed/corrupt input often returns partial failure or warnings rather than hard stop.
  - Relocation handling differs between `SHT_REL` and `SHT_RELA`; many methods explicitly rewrite offsets/values based on section type.
  - Incremental objects require output-section-offset correction when relocated offsets are interpreted against input buffers.
  - `Dwarf_line_info::one_addr2line` cache is explicitly not thread-safe.
  - Some unsupported DWARF v5 forms or line-table format variations cause early failure/skip behavior.
  - Memory ownership varies by decompression path (`owns_buffer_` flags) and must stay consistent.
- Study notes:
  - The file is organized by subsystem: reloc mapper, abbrevs, ranges, pubnames, DIEs, CU parser, line tables, addr2line cache.
  - The most reusable mental model is “reloc-aware readers over decompressed section buffers.”
  - For debugging, trace how offsets are converted: raw section bytes -> relocation adjustment -> possible output-section-offset correction -> final section-relative value.
