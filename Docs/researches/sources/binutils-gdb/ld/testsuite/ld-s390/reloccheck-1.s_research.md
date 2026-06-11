# Research: sources/binutils-gdb/ld/testsuite/ld-s390/reloccheck-1.s

Source group: `group-000504-4e9f4b46e7ad`
Grouped report: `Docs/researches/groups/group-000504-4e9f4b46e7ad_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-s390/reloccheck-1.s`
Purpose: minimal relocation-check test using `larl %r1, test` where `test` is later defined in `.data`. Important symbols: `start` and `test`; the leading `.byte 23` before `test` makes the symbol non-section-start. Integration role: checks that relocation validation uses the actual symbol location. Risk: no runtime logic, only relocation correctness.
