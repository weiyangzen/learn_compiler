# Research: sources/binutils-gdb/ld/testsuite/ld-arm/arm-app-abs32.s

Source group: `group-000498-5131708ad6af`
Grouped report: `Docs/researches/groups/group-000498-5131708ad6af_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-arm/arm-app-abs32.s`
ARM executable-side ABS32 relocation test. `_start` loads `.Lval`, which stores `lib_func1`, and defines `app_func2`. Integration role is checking absolute data relocations from app to library code. Study note: stack frame boilerplate is incidental.
