# Research: sources/binutils-gdb/gdb/auto-load.h

Source group: `group-000283-af2011777a3b`
Grouped report: `Docs/researches/groups/group-000283-af2011777a3b_research.md`

## `sources/binutils-gdb/gdb/auto-load.h`
- Purpose: declarations and shared globals for the auto-load subsystem.
- Important symbols: debug macros `auto_load_debug_printf` and `AUTO_LOAD_SCOPED_DEBUG_ENTER_EXIT`, globals controlling startup/local-gdbinit behavior, observer token `auto_load_new_objfile_observer_token`, loading/info command entry points, and `file_is_auto_load_safe`.
- Dependencies: forward declarations for `objfile`, `program_space`, `extension_language_defn`, and observer token types; implementation relies on wider CLI/observer infrastructure defined elsewhere.
- Integration role: consumers use this header to trigger objfile script loading, query safety, or attach ordering dependencies through the exported observer token.
- Risks/study notes: several globals are intentionally mutable runtime policy knobs; callers must distinguish `global_auto_load` startup gating from language-specific enable flags.
