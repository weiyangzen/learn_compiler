# Research: sources/binutils-gdb/gold/testsuite/tls_test_c.c

Source group: `group-000449-b62f7925a08d`
Grouped report: `Docs/researches/groups/group-000449-b62f7925a08d_research.md`

## `sources/binutils-gdb/gold/testsuite/tls_test_c.c`
- Purpose: tests TLS common symbols using OpenMP `threadprivate`, since GCC exposes that form from C/OpenMP.
- Symbols/config: `v7` under `#ifdef HAVE_OMP_SUPPORT`, functions `t11`, `t11_last`, macro `CHECK_EQ_OR_RETURN`. Integration: optional part of broader TLS suite. Risk/study: behavior is conditional; without OpenMP support these functions degenerate to always-success.
