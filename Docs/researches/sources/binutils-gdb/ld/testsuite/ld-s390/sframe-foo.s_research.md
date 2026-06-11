# Research: sources/binutils-gdb/ld/testsuite/ld-s390/sframe-foo.s

Source group: `group-000504-4e9f4b46e7ad`
Grouped report: `Docs/researches/groups/group-000504-4e9f4b46e7ad_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-s390/sframe-foo.s`
Purpose: tiny leaf `foo` function with CFI, multiplying `%r2` by 42 via `msgfi`. Integration role: simple companion function for SFrame tests, giving the linker another FDE/SFrame record to merge. Risk: almost none; its simplicity is intentional.
