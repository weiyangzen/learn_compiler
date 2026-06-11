# Research: sources/binutils-gdb/libiberty/bsearch_r.c

Source group: `group-000521-5a453b336f7a`
Grouped report: `Docs/researches/groups/group-000521-5a453b336f7a_research.md`

## `sources/binutils-gdb/libiberty/bsearch_r.c`
- Purpose: reentrant/context-carrying binary search variant.
- Important symbols: `bsearch_r(..., int (*compar)(const void *, const void *, void *), void *arg)`.
- Dependencies/configuration: same structure as `bsearch.c`, with comparator context.
- Integration role: provides a nonstandard but useful search helper independent of libc flavor.
- Risks:
  - Same `size_t` to `int` truncation issue via `lim`.
  - `bsearch_r` signatures differ across ecosystems; callers must match this exact comparator order and extra-arg placement.
- Study notes: algorithm is identical to `bsearch.c` except for threaded `arg`.
