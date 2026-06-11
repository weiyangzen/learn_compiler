# Research: sources/binutils-gdb/gdb/testsuite/gdb.base/longjmp.c

Source group: `group-000373-d1ce6c966143`
Grouped report: `Docs/researches/groups/group-000373-d1ce6c966143_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.base/longjmp.c`
Comprehensive `setjmp`/`longjmp` stepping test with three patterns: direct longjmp, inner-function longjmp, and longjmp hidden inside a stepped-over function. Important globals are `env`, `longjmps`, `resumes`, helper `call_longjmp`, `hidden_longjmp`, and marked lines `patt1/patt2/patt3`; integration role is verifying GDB catches and steps over nonlocal control transfers. Risk is platform/runtime dependence on setjmp semantics, but the patterns are standard.
