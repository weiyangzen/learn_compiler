# Research: sources/binutils-gdb/libiberty/concat.c

Source group: `group-000521-5a453b336f7a`
Grouped report: `Docs/researches/groups/group-000521-5a453b336f7a_research.md`

## `sources/binutils-gdb/libiberty/concat.c`
- Purpose: variadic string concatenation helpers, including in-place buffer filling and reallocating rebuilds.
- Important symbols:
  - Internal helpers `vconcat_length`, `vconcat_copy`.
  - Public `concat_length`, `concat_copy`, `concat_copy2`, `concat`, `reconcat`.
  - Global `libiberty_concat_ptr` used by `concat_copy2`.
- Dependencies/configuration: uses `XNEWVEC`, `free`, `strlen`, `memcpy`, varargs, optional `config.h`.
- Integration role: central convenience API for building strings without repeated manual sizing/copying.
- Risks:
  - `concat_copy2` relies on global writable destination pointer; not thread-safe and easy to misuse.
  - Length accumulation uses `unsigned long`; overflow is unchecked.
  - `reconcat` frees `optr` after copy, so overlapping source arguments that reference `optr` are only safe because free occurs after `vconcat_copy`.
- Study notes: API assumes the varargs list is terminated by a null pointer; empty strings contribute zero length but are copied normally.
