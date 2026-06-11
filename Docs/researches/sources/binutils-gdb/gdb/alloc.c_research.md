# Research: sources/binutils-gdb/gdb/alloc.c

Source group: `group-000276-6db9cd109c61`
Grouped report: `Docs/researches/groups/group-000276-6db9cd109c61_research.md`

## `sources/binutils-gdb/gdb/alloc.c`
Purpose: GDB-local definitions of `xmalloc`/`xrealloc`/`xcalloc`/`xmalloc_failed`, kept outside common libraries to avoid symbol clashes with libiberty/readline.

Important symbols/configuration:
- `xmalloc`, `xrealloc`, `xcalloc` guarantee non-NULL results or call `malloc_failure`.
- Zero-size allocations are coerced to size 1 to match libiberty semantics.

Dependencies/integration:
- Includes `libiberty.h` and `gdbsupport/errors.h`.
- Shared by both GDB and gdbserver according to the file comment.

Risks:
- This file must stay behavior-compatible with libiberty’s allocation helpers.
- The unusual placement means refactors into shared libraries can accidentally reintroduce duplicate symbol issues.

Study notes:
- Minimal code, but important build/linkage context.
- The key invariant is “never return NULL”; all callers may rely on that.
