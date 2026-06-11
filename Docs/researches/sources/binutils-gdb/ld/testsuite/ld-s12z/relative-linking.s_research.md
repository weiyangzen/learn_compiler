# Research: sources/binutils-gdb/ld/testsuite/ld-s12z/relative-linking.s

Source group: `group-000504-4e9f4b46e7ad`
Grouped report: `Docs/researches/groups/group-000504-4e9f4b46e7ad_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-s12z/relative-linking.s`
Purpose: S12Z relative-branch relocation test using `bra foo`, `brclr.b ... bar`, and `dbne ... wiz`. Important symbols are unresolved labels used in control-flow operands. Integration role: validates linker computation of PC-relative branch displacements across several instruction forms. Risk: only relocation placement is visible here.
