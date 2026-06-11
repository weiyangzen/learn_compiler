# Research: sources/binutils-gdb/gnulib/import/m4/malloc.m4

Source group: `group-000423-5a624366d322`
Grouped report: `Docs/researches/groups/group-000423-5a624366d322_research.md`

## `sources/binutils-gdb/gnulib/import/m4/malloc.m4`
Purpose: classify `malloc` against GNU and POSIX expectations, especially zero-size, `errno`, and `PTRDIFF_MAX` behavior. Important symbols: `_AC_FUNC_MALLOC_IF`, `gl_FUNC_MALLOC_GNU`, `gl_FUNC_MALLOC_POSIX`, `gl_FUNC_MALLOC_PTRDIFF`, `gl_CHECK_MALLOC_POSIX`, `REPLACE_MALLOC_FOR_MALLOC_POSIX`, `REPLACE_MALLOC_FOR_MALLOC_GNU`. Dependencies: `AC_CANONICAL_HOST`, `gl_STDLIB_H_DEFAULTS`, compile/run probes, glibc-version compile logic. Integration role: determines whether gnulib’s allocator wrappers must be used and whether downstream modules can assume failure semantics compatible with POSIX/GNU. Risks: the `PTRDIFF_MAX` safety check is compile-time heuristic, not runtime verification; platform tables encode historical knowledge that may age. Study notes: this file separates three concerns cleanly: `malloc(0)` nonnull, ptrdiff overflow safety, and `errno` on failure.
