# Research: sources/binutils-gdb/gdb/testsuite/gdb.guile/scm-frame-args.c

Source group: `group-000388-c48be80ca2a9`
Grouped report: `Docs/researches/groups/group-000388-c48be80ca2a9_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.guile/scm-frame-args.c`
Frame-argument inspection target using nested structs `s` and `ss`, helper initializers, and `foo(int, struct ss)` with a marked line `x = ss.a.m`. It depends only on stack-passed aggregates and helper calls, and its role is to validate Guile frame-argument access for scalars plus by-value structs.
