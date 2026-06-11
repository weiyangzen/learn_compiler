# Research: sources/binutils-gdb/gdb/expanded-symbol.h

Source group: `group-000301-41c3d2f33a20`
Grouped report: `Docs/researches/groups/group-000301-41c3d2f33a20_research.md`

## `sources/binutils-gdb/gdb/expanded-symbol.h`
Purpose: class definition for the eager/expanded implementation of `quick_symbol_functions`.

Important symbols/configuration: `expanded_symbols_functions` stores `std::vector<compunit_symtab *> m_compunit_symtabs`; reports `has_symbols=true`, `has_unexpanded_symtabs=false`; makes `expand_all_symtabs`, `dump`, `print_stats`, and `map_symbol_filenames` no-ops; and returns `nullptr` from `find_pc_sect_compunit_symtab` with a comment that the caller already iterates existing CUs.

Dependencies/integration: plugs into the `quick_symbol_functions` polymorphic API. The constructor takes ownership only of the vector container, not the CU objects themselves.

Risks: many methods are intentionally skeletal, so this implementation is only safe where callers tolerate limited quick-symbol capabilities. Lifetime of raw `compunit_symtab *` entries must outlive the object.

Study notes: compare this against lazy quick-symbol backends when studying GDB symbol loading; it is the minimal “already have everything in memory” adapter.
