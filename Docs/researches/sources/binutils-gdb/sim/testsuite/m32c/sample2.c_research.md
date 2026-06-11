# Research: sources/binutils-gdb/sim/testsuite/m32c/sample2.c

Source group: `group-000663-c1fb5c617413`
Grouped report: `Docs/researches/groups/group-000663-c1fb5c617413_research.md`

## `sources/binutils-gdb/sim/testsuite/m32c/sample2.c`
- Purpose: simple C entrypoint for the `sample2.x` target, driving calls into simulator-visible support functions.
- Important symbols/configuration: declares `exit(int)` and calls `foo(1,2,3,4)` then `exit(5)` from `start()`.
- Dependencies/integration: expects external `foo`/`exit` definitions, supplied in part by [`gloss.s`](sources/binutils-gdb/sim/testsuite/m32c/gloss.s). Useful for testing C-to-assembly linkage/calling convention.
- Risks: `foo` is undeclared in C, relying on old-style implicit declaration behavior or permissive compiler settings.
- Study notes: exposes ABI/call marshalling more than simulator instruction semantics.
