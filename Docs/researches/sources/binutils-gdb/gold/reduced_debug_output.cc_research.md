# Research: sources/binutils-gdb/gold/reduced_debug_output.cc

Source group: `group-000441-913097914167`
Grouped report: `Docs/researches/groups/group-000441-913097914167_research.md`

## `sources/binutils-gdb/gold/reduced_debug_output.cc`

Purpose: postprocesses DWARF `.debug_abbrev` and `.debug_info` to emit a reduced form that keeps only compile-unit DIEs and supporting abbreviations, preserving line-table reachability while shrinking debug output.

Important symbols/configuration:
- `Output_reduced_debug_info_section::get_die_end(...)`: walks DIE attributes using abbreviation metadata and DWARF forms to find the end of a compile-unit DIE.
- `Output_reduced_debug_abbrev_section::set_final_data_size()`: scans original abbrev tables, keeps only `DW_TAG_compile_unit` entries, remaps abbreviation numbers, and writes a compact abbrev stream.
- `Output_reduced_debug_abbrev_section::get_new_abbrev(...)`: maps old `(abbrev_offset, abbrev_number)` to new numbering/location.
- `Output_reduced_debug_info_section::set_final_data_size()`: walks compile units, rewrites headers for DWARF32/DWARF64, zeroes abbrev offset to the reduced abbrev table, and copies only the top-level DIE payload.
- `do_write(...)` in both classes falls back to original data if reduction previously failed.

Dependencies:
- DWARF enums/forms from `dwarf.h` / `elfcpp`.
- LEB128 and integer helpers from `int_encoding.h`.
- `Output_section` postprocessing buffers and output writing.

Integration role:
- Acts late in output generation, after sections are buffered, to replace bulky DWARF data with a parser-compatible skeleton for consumers that mainly need line information.

Risks:
- `get_die_end` only supports a subset of DWARF forms; unsupported modern or vendor forms force fallback.
- Some bounds checks happen before, not after, variable-length advances; malformed input can push `die` forward aggressively before the next loop check.
- Abbrev parsing detects end-of-entry via raw `0,0` byte pairs rather than decoding attribute/form LEBs semantically; correct for standard encoding, but brittle for corruption.
- Failure mode is warning plus passthrough, so size-reduction silently disappears rather than hard-failing.

Study notes:
- The reduction strategy is conservative: preserve compile-unit headers and DIEs, discard everything deeper.
- DWARF64 handling truncates away hypothetical >64-bit unit sizes by explicit rejection.
