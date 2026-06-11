# Research: sources/binutils-gdb/ld/testsuite/ld-arm/arm-static-app.s

Source group: `group-000498-5131708ad6af`
Grouped report: `Docs/researches/groups/group-000498-5131708ad6af_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-arm/arm-static-app.s`
Static-link baseline app. `_start` calls `app_func`, which calls `app_func2`; all are local. Integration role is contrasting with app/library shared-link tests where PLT/GOT may appear. Risk/study: same function skeleton as `arm-app.s`, different symbol resolution context.
