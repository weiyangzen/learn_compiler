# Research: sources/binutils-gdb/gdb/testsuite/gdb.base/step-symless.c

Source group: `group-000376-0a9abed76bce`
Grouped report: `Docs/researches/groups/group-000376-0a9abed76bce_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.base/step-symless.c`
Purpose: compare stepping through functions with and without symbols/debug info. Static volatile `v` is incremented in `symless()` and `symful()`, and `main` calls them in order. Study note: intended to be compiled/stripped so one function lacks symbol richness.
