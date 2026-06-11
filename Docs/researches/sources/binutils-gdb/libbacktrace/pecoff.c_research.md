# Research: sources/binutils-gdb/libbacktrace/pecoff.c

Source group: `group-000511-65c1c80f9515`
Grouped report: `Docs/researches/groups/group-000511-65c1c80f9515_research.md`

## `sources/binutils-gdb/libbacktrace/pecoff.c`
- Purpose: PE/COFF executable reader that extracts DWARF sections and COFF symbols for file/line and syminfo lookups.
- Important symbols: PE/COFF header structs, `debug_section_names`, `coff_initialize_syminfo`, `coff_syminfo`, `coff_add`, `backtrace_initialize`, dummy callbacks `coff_nodebug`/`coff_nosyms`.
- Key behavior: validates DOS+PE headers, maps section/symbol/string tables, collects DWARF sections by name, builds a sorted function-symbol table, and registers symbol/fileline handlers in `backtrace_state`.
- Dependencies: `backtrace_get_view`/`backtrace_release_view`, `backtrace_alloc/free`, `backtrace_qsort`, `backtrace_dwarf_add`, `backtrace_close`, optional `GetModuleHandle` on Windows.
- Integration role: one of the object-format-specific initialization backends; it populates shared state used later by `backtrace_full` and `backtrace_syminfo`.
- Risks: assumes native endianness for on-disk words; only function symbols are indexed; data symbols are intentionally skipped; some lifetime assumptions depend on never releasing mapped debug views after registration.
- Study notes: the split between DWARF file/line data and COFF symbol-table syminfo is important; this backend supports “symbols only”, “DWARF only”, or both.
