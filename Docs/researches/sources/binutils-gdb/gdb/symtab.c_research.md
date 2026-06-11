# Research: sources/binutils-gdb/gdb/symtab.c

Source group: `group-000360-9f87456ede30`
Grouped report: `Docs/researches/groups/group-000360-9f87456ede30_research.md`

## `sources/binutils-gdb/gdb/symtab.c`
Purpose: central GDB symbol-table implementation for symbol/name lookup, source-line mapping, completion, and user-facing `info`/`rbreak` commands. It bridges raw objfile/minsym/compunit data with language-specific lookup policy, CLI/MI output, and architecture-specific address/prologue handling.

Important symbols and configuration:
- `main_info` + `main_progspace_key`: per-`program_space` cache of inferred main function name/language, reset when objfiles disappear.
- `symbol_cache`, `block_symbol_cache`, `symbol_cache_slot`: per-program-space caches for global/static lookups, keyed by `(current objfile context, name, domain)`. Tuned by `DEFAULT_SYMBOL_CACHE_SIZE`, `MAX_SYMBOL_CACHE_SIZE`, `symbol_cache_size`, and `set/show maintenance symbol-cache-size`.
- `general_symbol_info::compute_and_set_names`, `symbol_find_demangled_name`, `create_demangled_names_hash`: shared mangled/demangled-name storage in `objfile_per_bfd_storage`, avoiding repeated demangling and preserving language detection.
- Lookup pipeline:
  - `lookup_symbol[_in_language|_search_name]`
  - `lookup_symbol_aux`
  - `lookup_local_symbol`
  - `language_defn::lookup_symbol_nonlocal`
  - `lookup_global_or_static_symbol`
  - `lookup_symbol_in_objfile` / `_via_quick_fns`
- Source/PC mapping:
  - `find_compunit_symtab_for_pc_sect`
  - `find_sal_for_pc_sect`, `find_sal_for_pc`
  - `find_line_symtab`, `find_pc_for_line`, `find_pc_range_for_sal`
  - `skip_prologue_sal`, `skip_prologue_using_linetable`, `find_epilogue_using_linetable`
- User-configurable behavior:
  - `multiple_symbols_mode` (`ask`/`all`/`cancel`)
  - `basenames_may_differ`
  - `ignore_prologue_end_flag`
  - debug knobs `symtab_create_debug`, `symbol_lookup_debug`

Dependencies and interactions:
- Heavy integration with GDB core types: `objfile`, `program_space`, `compunit_symtab`, `symtab`, `block`, `symbol`, `minimal_symbol`, `linetable`, `gdbarch`.
- Language hooks drive behavior: `language_def(...)->lookup_symbol_nonlocal`, `lookup_symbol_local`, name matchers, demanglers, search-name hashes, primitive-type lookup.
- Uses quick/partial symbol APIs (`objfile->search`, `lookup_symbol_language`, `find_pc_sect_compunit_symtab`) so full debug info is expanded lazily.
- Depends on architecture/target helpers for relocations, trampolines, function descriptors, entrypoint/prologue skipping, overlays, and ifunc resolution.
- CLI/MI integration via command registration in `INIT_GDB_FILE(symtab)`, option parsing/completion, and `ui_out`.

Integration role:
- This is a hub module: expression evaluation, breakpoint placement, backtraces, symbol completion, `info sources/functions/variables/types/modules/main`, and filename-based lookup all rely on it.
- It also maintains cache coherency through objfile observers: `new_objfile`, `free_objfile`, `all_objfiles_removed`.

Risks and edge cases:
- Cache keys are approximate by design; correctness relies on including `objfile_context` for global lookups. Wrong invalidation or missed context would yield stale/wrong symbol choices.
- Many heuristics handle incomplete or inconsistent debug info: psymtab-vs-symtab mismatches trigger `error_in_psymtab_expansion`, section matching for separate debug files is best-effort, and line/prologue inference can fall back across multiple mechanisms.
- Filename matching has platform-sensitive behavior (`HAS_DRIVE_SPEC`, `IS_ABSOLUTE_PATH`, canonicalization), and `basenames_may_differ` trades performance for correctness.
- Prologue/epilogue detection mixes DWARF flags, linetables, and arch hooks; optimized/inlined/overlayed code paths remain fragile.
- Global symbol search may expand large numbers of symtabs/minsyms; this file contains many `QUIT` checks to keep long scans interruptible.

Study notes:
- Read this file in layers: name storage/demangling, symbol lookup flow, PC↔source mapping, then command/completion surfaces.
- The most important control paths are `lookup_symbol_aux` and `find_sal_for_pc_sect`; both encode fallback policy accumulated over many debug formats and languages.
- `global_symbol_searcher` is the best entry point for understanding `info functions/variables/types/modules` behavior and how debug symbols/minsyms are combined.
- `skip_prologue_sal` is the main breakpoint-placement/prologue policy function and shows how line info, architecture hooks, and inline-function handling are reconciled.
