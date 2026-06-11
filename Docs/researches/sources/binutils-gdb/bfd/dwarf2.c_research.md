# Research: sources/binutils-gdb/bfd/dwarf2.c

Source group: `group-000095-f57945f6b51d`
Grouped report: `Docs/researches/groups/group-000095-f57945f6b51d_research.md`

## `sources/binutils-gdb/bfd/dwarf2.c`
- Purpose: the main DWARF2-5 implementation for BFD line/function/variable lookup, separate debug file handling, `.gnu_debugaltlink`, range/rnglists parsing, symbol bias discovery, and ELF fallback function lookup.
- Important symbols/deps: primary state lives in `dwarf2_debug` with primary/alt `dwarf2_debug_file`; major decoded objects are `comp_unit`, `abbrev_info`, `line_info_table`, `funcinfo`, `varinfo`; indexing uses a hybrid address trie plus a CU splay tree; dependencies include BFD/ELF APIs, `dwarf2.h`, `demangle.h`, `hashtab.h`, and `splay-tree.h`.
- Integration role: `_bfd_dwarf2_slurp_debug_info` loads and relocates debug sections, `stash_comp_unit`/`parse_comp_unit` lazily decode CUs, `decode_line_info` builds searchable line tables, and `_bfd_dwarf2_find_nearest_line(_with_alt)` / `_bfd_dwarf2_find_inliner_info` expose the lookup interface used by higher-level symbolization code.
- Performance/config: repeated symbol lookups can switch on name-based caches after `STASH_INFO_HASH_TRIGGER`; relocatable objects get synthetic non-overlapping section VMAs via `place_sections` so address-based lookup remains meaningful before final link addresses exist.
- Risks/study: this file is dense with ownership, boundary, and format-version branching; hotspots worth re-reading are form decoding in `read_attribute_value`, range ingestion (`read_ranges`/`read_rnglists`), binary-search lookup code that uses `mid + 1`, and lazy-cache invalidation around section VMAs.
- Notable visible oddities: the compressed-name table contains unusual mappings such as `.debug_srcinfo` -> `.zebug_srcinfo`, and the multi-op `DW_LNS_advance_pc` branch assigns `address` rather than incrementing it, both of which are good audit points before behavior changes.
