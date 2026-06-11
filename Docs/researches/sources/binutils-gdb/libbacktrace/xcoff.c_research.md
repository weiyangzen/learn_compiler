# Research: sources/binutils-gdb/libbacktrace/xcoff.c

Source group: `group-000511-65c1c80f9515`
Grouped report: `Docs/researches/groups/group-000511-65c1c80f9515_research.md`

## `sources/binutils-gdb/libbacktrace/xcoff.c`
- Purpose: XCOFF/AIX backend for symbol and file/line resolution, with both DWARF and native line-number support.
- Important symbols: many on-disk structs for XCOFF and AIX archives, `xcoff_initialize_syminfo`, `xcoff_initialize_fileline`, `xcoff_lookup_pc`, `xcoff_fileline`, `xcoff_add`, `xcoff_add_shared_libs`, `backtrace_initialize`.
- Key behavior: parses executable or shared-object XCOFF headers, computes load bias, builds sorted symbol tables, optionally builds native function/line/include mappings from line-number entries, and prefers DWARF when present.
- Dependencies: `backtrace_get_view`, `backtrace_alloc/free`, `backtrace_qsort`, `backtrace_vector_*`, `backtrace_dwarf_add`, `backtrace_open/close`, optional AIX `loadquery`.
- Integration role: the most elaborate format backend in this subset; it also extends lookups to shared libraries on AIX when loader data is available.
- Risks: many packed-format assumptions; heavy reliance on correct auxiliary-symbol interpretation; some string names are duplicated with `strdup` and become permanent process data; multiple fallback modes make behavior subtle.
- Study notes: the native XCOFF line-number path is distinct from DWARF and worth studying separately; it uses sorted vectors and `bsearch` much like the syminfo path.
