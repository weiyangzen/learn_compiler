# Research: sources/binutils-gdb/bfd/xsym.c

Source group: `group-000153-c81cd171709e`
Grouped report: `Docs/researches/groups/group-000153-c81cd171709e_research.md`

## `sources/binutils-gdb/bfd/xsym.c`
Purpose: BFD backend for legacy CodeWarrior/Mac OS classic `xSYM` debug symbol files. It identifies the format (`bfd_sym_object_p`), reads/parses on-disk tables into `bfd_sym_*` structs, exposes display helpers for dump-style tooling, and registers the `sym_vec` target with mostly generic/no-op BFD operations.

Important symbols/configuration: `sym_vec` is the target descriptor and wires most jump tables to generic or no-symbol handlers. `pstrcmp` compares Pascal-style length-prefixed version strings. `compute_offset` maps 1-based xSYM table indices into paged file offsets. Version handling is partial: `bfd_sym_read_version` recognizes 3.1-3.5, but header/table parsing is really implemented for 3.2/3.3; `bfd_sym_read_header_v34` aborts, and several fetchers for CTTE/FITE/CONST always return `-1`. `bfd_sym_scan` loads the header and full name table, then creates a synthetic `"symbols"` section.

Dependencies: relies on BFD core I/O/allocation/endian helpers such as `bfd_read`, `bfd_seek`, `bfd_getb16/32`, `_bfd_alloc_and_read`, `bfd_make_section_anyway_with_flags`, plus types declared in `xsym.h`. All parsed fields assume big-endian on-disk encoding.

Integration role: this is a read-mostly introspection backend, not a full symbol producer/consumer. Symbol-table APIs like `bfd_sym_get_symtab_upper_bound` and `bfd_sym_canonicalize_symtab` return zero, so the main integration value is format recognition plus structured table decoding/printing for xSYM metadata.

Risks: several visible correctness hazards. `bfd_sym_fetch_file_references_table_entry` declares `unsigned char buf[8]` but reads `entry_size = 10` bytes into it, a stack overflow bug. Unsupported versions 3.4/3.5 may hard-abort via `bfd_sym_read_header_v34`. Multiple tables are stubbed as invalid/unimplemented, so consumers must tolerate partial coverage. `bfd_sym_symbol_name` trusts preloaded name-table layout and returns sentinel strings like `"\09[INVALID]"` rather than structured errors. Variable-length type parsing in `bfd_sym_print_type_information` is permissive and can emit partial results on malformed buffers.

Study notes: the file is organized in layers: low-level parsing helpers, per-table fetchers, pretty-printers/dumpers, then BFD target glue. Most tables use fixed-size entries addressed by paged offsets; type info is the main variable-length exception. xSYM indices are effectively 1-based for fetch routines, with index 0 treated as invalid/special.
