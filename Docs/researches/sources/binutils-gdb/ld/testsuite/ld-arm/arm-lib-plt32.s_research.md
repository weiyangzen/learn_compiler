# Research: sources/binutils-gdb/ld/testsuite/ld-arm/arm-lib-plt32.s

Source group: `group-000498-5131708ad6af`
Grouped report: `Docs/researches/groups/group-000498-5131708ad6af_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-arm/arm-lib-plt32.s`
ARM library-side PLT32 test. `lib_func1` calls `app_func2(PLT)` explicitly; `lib_func2` is inert. Integration role is ensuring PLT-marked call relocations are emitted/handled distinctly. Study note: explicit `(PLT)` makes intent obvious.
