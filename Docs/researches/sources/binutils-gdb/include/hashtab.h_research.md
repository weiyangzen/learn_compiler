# Research: sources/binutils-gdb/include/hashtab.h

Source group: `group-000482-122a132eb353`
Grouped report: `Docs/researches/groups/group-000482-122a132eb353_research.md`

## `sources/binutils-gdb/include/hashtab.h`
Purpose: public API and exposed structure for expandable open-addressed hash tables. Important symbols: callback typedefs for hash/equality/delete/traversal/allocation, reserved sentinels `HTAB_EMPTY_ENTRY`/`HTAB_DELETED_ENTRY`, concrete `struct htab` state fields, creation variants with custom allocators, lookup/insert/remove/traverse/stat helpers, and stock pointer/string hash/equality plus `iterative_hash`. Dependency is `ansidecl.h`; integration role is foundational utility code used across binutils/GCC/GDB. Risks/study notes: because `struct htab` is public, layout is ABI-visible; equality callbacks may accept asymmetric argument types, which forbids some lookup helpers unless caller supplies the hash explicitly.
