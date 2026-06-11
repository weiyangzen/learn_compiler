# Research: sources/binutils-gdb/gnulib/import/m4/memrchr.m4

Source group: `group-000423-5a624366d322`
Grouped report: `Docs/researches/groups/group-000423-5a624366d322_research.md`

## `sources/binutils-gdb/gnulib/import/m4/memrchr.m4`
Purpose: detect declaration and presence of `memrchr`. Important symbols: `gl_FUNC_MEMRCHR`, `HAVE_DECL_MEMRCHR`. Dependencies: `AC_USE_SYSTEM_EXTENSIONS`, `gl_STRING_H_DEFAULTS`, `AC_CHECK_DECLS_ONCE`, `AC_CHECK_FUNCS`. Integration role: informs whether gnulib must declare or implement reverse memory search. Risks: again, no behavior probe. Study notes: declaration and function checks are deliberately separate because some systems may export the symbol without a prototype.
