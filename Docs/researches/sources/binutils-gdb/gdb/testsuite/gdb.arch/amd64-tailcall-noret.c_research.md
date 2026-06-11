# Research: sources/binutils-gdb/gdb/testsuite/gdb.arch/amd64-tailcall-noret.c

Source group: `group-000369-ab58681683ce`
Grouped report: `Docs/researches/groups/group-000369-ab58681683ce_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.arch/amd64-tailcall-noret.c`
Source for the noreturn-tailcall case. Global volatile `v = 1` forces `mayret` down the `noret(x)` path; attributes `noinline`, `noclone`, and `noreturn` are key to preserving structure. Integration role is to generate a sibling call into a function that conditionally ends in `abort()`. Study note: because `v` is initialized true, normal runtime never reaches `main`’s return.
