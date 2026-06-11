# Research: sources/binutils-gdb/gdb/expanded-symbol.c

Source group: `group-000301-41c3d2f33a20`
Grouped report: `Docs/researches/groups/group-000301-41c3d2f33a20_research.md`

## `sources/binutils-gdb/gdb/expanded-symbol.c`
Purpose: `quick_symbol_functions` implementation for objfiles whose symbols are already fully expanded, avoiding any lazy symtab expansion machinery.

Important symbols/configuration: `expanded_symbols_functions::find_last_source_symtab`, `lookup_global_symbol_language`, `search`, and `find_symbol_by_address`. `search` intentionally skips prefiltering by `lookup_name`/`symbol_matcher` and simply passes matching compunits to the callback because all symtabs are already expanded.

Dependencies/integration: relies on `compunit_symtab`, `symtab`, `source` helpers like `symtab_to_fullname`, and the `quick-symbol` interface defined elsewhere. The file is targeted at eager symbol producers, explicitly mentioning JIT reader use.

Risks: `lookup_global_symbol_language` is a stub that always returns `language_unknown` and reports no symbol found; callers relying on language deduction will get nothing here. `search` may do more work than lazy implementations because it delegates symbol filtering to callbacks after compunit selection.

Study notes: the key design choice is “do not build secondary indexes; just iterate the existing expanded CU list.” This is simple but shifts selectivity and performance tradeoffs to callers.
