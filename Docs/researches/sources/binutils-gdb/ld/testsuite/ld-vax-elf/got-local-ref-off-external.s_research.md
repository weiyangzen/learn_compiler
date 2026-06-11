# Research: sources/binutils-gdb/ld/testsuite/ld-vax-elf/got-local-ref-off-external.s

Source group: `group-000506-bcb396de227a`
Grouped report: `Docs/researches/groups/group-000506-bcb396de227a_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-vax-elf/got-local-ref-off-external.s`
VAX reference file using `movab` on local hidden/visible symbols and external `baz` with offsets `+1/+2`. Purpose is to test relocations for external/local objects with explicit offsets. Integration depends on companion definition/aux files. Risk/study: `baz+1` and `baz+2` distinguish plain symbol relocations from symbol-plus-addend forms.
