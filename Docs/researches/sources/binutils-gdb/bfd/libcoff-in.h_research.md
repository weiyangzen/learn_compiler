# Research: sources/binutils-gdb/bfd/libcoff-in.h

Source group: `group-000140-afe64ddafadb`
Grouped report: `Docs/researches/groups/group-000140-afe64ddafadb_research.md`

## `sources/binutils-gdb/bfd/libcoff-in.h`
- Hand-maintained private COFF header defining the core COFF/XCOFF/PE per-BFD state, linker hash structures, debug-merge/link bookkeeping, and exported backend functions from `coffgen.c`, `cofflink.c`, and `xcofflink.c`.
- Important symbols/configuration: `coff_data_type` stores symbol/string tables, conversion tables, per-format flags (`go32`, `pe`, `long_section_names`), linker state, cached line/DWARF info, timestamps, and section hash tables; `pe_data_type` extends it with PE optional-header/build-id/COMDAT state; `xcoff_tdata` adds TOC/alignment/csect tracking. Accessor macros like `coff_data`, `obj_symbols`, `obj_coff_strings`, `pe_data`, `xcoff_data` are the main entry points.
- Integration role: this file defines how generic BFD attaches COFF-family state to `bfd->tdata`, and how the COFF linker extends generic `bfd_link_hash_table` via `struct coff_link_hash_table` and `struct coff_link_hash_entry`. The `coff_final_link_info` and debug merge structures show that COFF final link is multi-pass and symbol-table-rewrite heavy.
- Dependencies: `bfdlink.h`, `coff-bfd.h`, `hashtab.h`, `hidden.h`; uses generic BFD link/symbol/section types and COFF internals like `internal_syment`, `internal_reloc`, `internal_auxent`.
- Risks: ownership flags (`keep_raw_syms`, `keep_syms`, `keep_strings`) are easy to misuse; symbol index sentinel values (`-1/-2/-3`) in `coff_link_hash_entry::indx` are protocol-like state; debug merge and relocatable-link buffers in `coff_final_link_info` imply large transient memory use and format-specific renumbering complexity.
- Study notes: read this as the stable data contract for COFF-family backend code. The function lists cleanly separate object-file operations (`coff_*`), generic COFF link steps (`_bfd_coff_*`), and XCOFF-specialized linking (`_bfd_xcoff_*`).
