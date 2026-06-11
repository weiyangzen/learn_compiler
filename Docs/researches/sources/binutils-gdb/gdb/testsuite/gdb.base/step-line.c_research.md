# Research: sources/binutils-gdb/gdb/testsuite/gdb.base/step-line.c

Source group: `group-000376-0a9abed76bce`
Grouped report: `Docs/researches/groups/group-000376-0a9abed76bce_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.base/step-line.c`
Purpose: test `step`/`next` with `#line` remapping. `f1` and `f2` interleave calls to `dummy` with `#line` directives switching between `step-line.c` and synthetic `step-line.inp`, and `main` drives the functions. Risk/study note: line-table fidelity is the whole point; source locations intentionally jump between files.
