# Research: sources/binutils-gdb/gdb/testsuite/gdb.reverse/step-indirect-call-thunk.c

Source group: `group-000391-13db60c62c44`
Grouped report: `Docs/researches/groups/group-000391-13db60c62c44_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.reverse/step-indirect-call-thunk.c`
Small indirect-call stepping test: `apply` takes a function pointer and invokes `inc`, and `main` returns `apply(inc, 41)`. The marked comments suggest the focus is stepping across indirect-call thunks rather than data state.
