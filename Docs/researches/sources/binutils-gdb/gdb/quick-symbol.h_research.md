# Research: sources/binutils-gdb/gdb/quick-symbol.h

Source group: `group-000345-355d4bc9280d`
Grouped report: `Docs/researches/groups/group-000345-355d4bc9280d_research.md`

## `sources/binutils-gdb/gdb/quick-symbol.h`
- Purpose: abstract interface for “quick” symbol access, allowing symbol readers to answer symbol/file queries without eagerly expanding full debug info.
- Important symbols/config: `block_search_flag_values` (`SEARCH_GLOBAL_BLOCK`, `SEARCH_STATIC_BLOCK`); callback typedefs like `symbol_filename_listener`, `search_symtabs_file_matcher`, `search_symtabs_symbol_matcher`, `search_symtabs_lang_matcher`, `compunit_symtab_iteration_callback`; abstract class `quick_symbol_functions`.
- Key API surface: capability checks (`has_symbols`, `has_unexpanded_symtabs`), source/symbol lookup (`find_last_source_symtab`, `lookup_global_symbol_language`, `find_symbol_by_address`, `find_pc_sect_compunit_symtab`), bulk expansion (`expand_all_symtabs`), filename enumeration (`map_symbol_filenames`), and the flexible `search(...)` entry point that can filter by file, symbol name, language, block scope, and domain before invoking a compunit callback.
- Dependencies/integration: depends on `symtab.h`, `iteration-status.h`, and GDB symbol abstractions like `objfile`, `symtab`, `compunit_symtab`, `lookup_name_info`, `bound_minimal_symbol`.
- Risks: the interface is performance-sensitive and semantically subtle, especially `search(...)` where some filtering is advisory (“may be skipped”); implementors must preserve expansion/laziness guarantees and callback stop behavior.
- Study notes: treat this as a vtable contract for symbol-reader backends; the comments on `search(...)` are the real semantic spec.
