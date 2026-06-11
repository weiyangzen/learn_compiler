# Research: sources/binutils-gdb/gold/testsuite/ver_test_pr16504_b.c

Source group: `group-000449-b62f7925a08d`
Grouped report: `Docs/researches/groups/group-000449-b62f7925a08d_research.md`

## `sources/binutils-gdb/gold/testsuite/ver_test_pr16504_b.c`
- Purpose: defines versioned alias `foo@VER2` and an IFUNC `foo` resolved by `resolve_foo`.
- Symbols/config: `.symver new_foo,foo@VER2`, `__attribute__((ifunc("resolve_foo")))`. Integration: reproduces PR16504 around versioned undefs with IFUNC/LTO. Risk/study: tricky because one logical name participates in both versioned aliasing and IFUNC resolution.
