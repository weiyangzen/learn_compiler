# Research: sources/binutils-gdb/include/coff/ecoff.h

Source group: `group-000478-0e698fdf6f40`
Grouped report: `Docs/researches/groups/group-000478-0e698fdf6f40_research.md`

## `sources/binutils-gdb/include/coff/ecoff.h`
- Purpose and integration: target-independent ECOFF glue for BFD. It centralizes ECOFF magics, special sections/flags, stab helpers, AUX access macros, and the major in-memory interfaces for ECOFF debug info reading, line lookup, and swap operations.
- Important symbols and risks: `MIPS_MAGIC_*`, `ALPHA_MAGIC*`, section-type constants, `AUX_GET_*`/`AUX_PUT_*`, `struct ecoff_debug_info`, `struct ecoff_find_line`, and `struct ecoff_debug_swap`. It depends on `coff/sym.h` plus BFD byte-swap helpers. Risks come from raw external buffers stored as `void *`/`unsigned char *`, target-specific size/function tables that must match exact on-disk layouts, and comments indicating some link-time fields are transitional.
