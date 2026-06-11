# Research: sources/binutils-gdb/zlib/test/infcover.c

Source group: `group-000673-7331ecb4d131`
Grouped report: `Docs/researches/groups/group-000673-7331ecb4d131_research.md`

## `sources/binutils-gdb/zlib/test/infcover.c`
- Purpose: coverage-oriented white-box test for inflate internals, including error paths and memory-failure scenarios not reachable from black-box tests.
- Important symbols/configuration: defines custom allocation tracker (`mem_zone`, `mem_item`, `mem_setup()/mem_limit()/mem_done()`), hex decoder `h2b()`, generic inflate driver `inf()`, raw/block-level probes `try()`, and dedicated coverage groups (`cover_support`, `cover_wrap`, `cover_back`, `cover_inflate`, `cover_trees`, `cover_fast`).
- Dependencies/integration: includes public `zlib.h` plus internal `inftrees.h` and `inflate.h` under `#define ZLIB_INTERNAL`; directly manipulates `struct inflate_state` and calls `inflate_table()` to hit internal branches.
- Risks/study notes: this test intentionally depends on internal data structures and error strings, so it is fragile across internal refactors; good file to study for inflate state-machine edge cases and for which invariants upstream considers important.
