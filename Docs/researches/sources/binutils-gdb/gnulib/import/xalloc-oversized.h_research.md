# Research: sources/binutils-gdb/gnulib/import/xalloc-oversized.h

Source group: `group-000428-b527c3947598`
Grouped report: `Docs/researches/groups/group-000428-b527c3947598_research.md`

## `sources/binutils-gdb/gnulib/import/xalloc-oversized.h`
Purpose: macro helpers for rejecting impossible or overflowed allocation sizes before calling allocators. It checks whether `n * s` exceeds `min(PTRDIFF_MAX, SIZE_MAX - 1)`.

Important symbols/configuration: internal `__xalloc_oversized(n, s)` division-based check and public `xalloc_oversized(n, s)` with compiler-specific fast paths using `__builtin_mul_overflow_p` or `__builtin_mul_overflow`. Includes `<stddef.h>` and `<stdint.h>`.

Dependencies/integration: header-only utility for allocation helpers elsewhere in gnulib/binutils-gdb. The logic is ABI-neutral but safety-critical around memory sizing.

Risks: macro arguments must be side-effect free; the comment explicitly warns about narrower integer types and recommends casts in allocator calls. GNU C statement-expression use appears in one branch, so portability is intentionally compiler-conditioned.

Study notes: the `SIZE_MAX - 1` convention is a gnulib policy choice, not a generic C rule.
