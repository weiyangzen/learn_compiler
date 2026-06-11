# Research: sources/binutils-gdb/gdb/coffread.c

Source group: `group-000289-985783d0fdab`
Grouped report: `Docs/researches/groups/group-000289-985783d0fdab_research.md`

## `sources/binutils-gdb/gdb/coffread.c`
- Purpose: registers and implements GDB’s COFF symbol-file reader, mainly producing minimal symbols and deferring richer debug info to DWARF/separate debug files when present.
- Important symbols: `coff_reader` owns read state; `symfile_read` orchestrates string-table setup, symbol scanning, PE detection, and fallback debug-file logic; `symtab_read` iterates raw COFF symbols and records minimal symbols; `read_one_sym` reads/swaps one symbol plus aux entries; `record_minimal_symbol` filters TDESC/import-fixup noise; `coff_sym_fns` registers the reader with `add_symtab_fns`.
- Dependencies: depends on BFD COFF internals (`coff_data`, `bfd_coff_swap_sym_in`), symbol-table/minimal-symbol APIs, DWARF initialization, PE export fallback (`coff-pe-read.h`), gdbarch hooks, and CLI styling for filenames in errors.
- Integration role: this is the object-file loader path for `bfd_target_coff_flavour`. It populates enough symbol info for symbolic addresses/backtraces, then attempts DWARF or separate debug files for richer data.
- Risks: implementation reads BFD-private data directly, called out by comments as a FIXME. PE handling is special-cased because symbol values are section-relative there; mistakes in `c_sclass` coverage could mis-relocate symbols. `getsymname` uses a static buffer for short names, so it is not reentrant/thread-safe on its own.
- Study notes: when PE has no COFF symbols, `read_minsyms` falls back to export-table reading. After installing PE minsyms, `_imp_`/`__imp_` data symbols are used to retag matching text symbols as `mst_solib_trampoline`.
