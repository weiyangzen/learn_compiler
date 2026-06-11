# Research: sources/binutils-gdb/bfd/syms.c

Source group: `group-000150-3cbcc062b091`
Grouped report: `Docs/researches/groups/group-000150-3cbcc062b091_research.md`

## `sources/binutils-gdb/bfd/syms.c`
- Purpose: generic symbol-table support for BFD plus shared STABS line lookup logic used by COFF/ELF back ends.
- Important symbols: `bfd_set_symtab`, `bfd_is_local_label`, `bfd_print_symbol_vandf`, `_bfd_generic_make_empty_symbol`, `bfd_decode_symclass`, `bfd_symbol_info`, `_bfd_generic_read_minisymbols`, `_bfd_generic_minisymbol_to_symbol`; STABS lookup centers on `struct indexentry`, `struct stab_find_info`, `_bfd_stab_section_find_nearest_line`, and `_bfd_stab_cleanup`.
- Dependencies: dispatches heavily through target vectors (`BFD_SEND` macros documented elsewhere), uses section flag semantics to derive nm-style symbol classes, and uses `aout/stab_gnu.h` constants for source/line recovery. Relocatable `.stab` handling depends on canonicalized relocations and assumes simple 32-bit absolute fixups.
- Integration role: this is common infrastructure every back end can reuse. Back ends provide target-specific symbol readers/writers, but generic helpers supply canonical symbol allocation, mini-symbol fallback, symbol printing/classification, and a reusable STABS nearest-line engine with optional caching.
- Risks: symbol classification is heuristic for COFF special sections and incomplete for all formats; `bfd_symbol_error_name` is a sentinel pointer, so equality checks rely on address identity; STABS parsing mutates cached function-name strings in place by replacing `:` with `\0`; the line-lookup path explicitly notes missing support for split `.stab`/`.stabstr` sections.
- Study notes: separate the “generic symbol API” half from the “STABS source lookup” half. For the STABS path, pay attention to compilation-unit string table switching (`stroff`), index-table precomputation, and the cached fast path keyed by address range.
