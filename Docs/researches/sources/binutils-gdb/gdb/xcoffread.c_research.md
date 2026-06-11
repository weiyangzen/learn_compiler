# Research: sources/binutils-gdb/gdb/xcoffread.c

Source group: `group-000403-a0674f51b788`
Grouped report: `Docs/researches/groups/group-000403-a0674f51b788_research.md`

## `sources/binutils-gdb/gdb/xcoffread.c`
- Purpose: XCOFF/AIX symbol-file reader focused on TOC discovery, minimal-symbol recovery, DWARF section naming, and import-file counting.
- Important symbols: `xcoff_symfile_info` stores per-objfile `toc_offset`; `xcoff_find_toc_offset` scans raw COFF symbols/auxents for `XMC_TC0`; `read_xcoff_minimal_symbols` rebuilds minimal symbols from XCOFF/STABS-era symbol tables; `xcoff_symfile_read` initializes TOC, minimal symbols, and DWARF2 using XCOFF section names; `xcoff_get_n_import_files` parses `.loader` or core `.ldinfo`.
- Dependencies/integration: depends on BFD COFF/XCOFF internals, `registry<objfile>`, DWARF2 section initialization, and minimal-symbol reader infrastructure.
- Risks: raw symbol scanning is format-fragile and emits warnings/complaints on unexpected storage classes or malformed sections; TOC detection assumes the relevant symbol exists and is unique enough to warn on duplicates.
- Study notes: the file is intentionally narrow: it does not build full symbols itself, but prepares enough metadata for AIX/XCOFF integration and old-library usability.
