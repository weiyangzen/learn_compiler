# Research: sources/binutils-gdb/ld/testsuite/ld-s390/pltoffset-1.s

Source group: `group-000504-4e9f4b46e7ad`
Grouped report: `Docs/researches/groups/group-000504-4e9f4b46e7ad_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-s390/pltoffset-1.s`
Purpose: tests `foo@PLT` reference from `main` in a very small 31-bit object, then defines `foo` as data rather than code. Integration role: likely probes linker handling of PLT offsets or symbol-type mismatches when a PLT reference targets a non-function definition. Risk: intentionally odd `foo` definition is the whole edge case.
