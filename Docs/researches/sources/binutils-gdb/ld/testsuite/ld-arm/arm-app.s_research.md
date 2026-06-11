# Research: sources/binutils-gdb/ld/testsuite/ld-arm/arm-app.s

Source group: `group-000498-5131708ad6af`
Grouped report: `Docs/researches/groups/group-000498-5131708ad6af_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-arm/arm-app.s`
ARM executable-side call/data relocation fixture. `_start` calls `app_func`, which calls `lib_func1`; `.data` stores `data_obj`. Integration role is app-vs-library relocation behavior, likely with PIE/shared/static variants. Study note: `app_func2` is the library callback target.
