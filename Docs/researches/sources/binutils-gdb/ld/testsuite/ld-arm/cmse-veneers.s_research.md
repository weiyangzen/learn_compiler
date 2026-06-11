# Research: sources/binutils-gdb/ld/testsuite/ld-arm/cmse-veneers.s

Source group: `group-000499-222dd1198ac6`
Grouped report: `Docs/researches/groups/group-000499-222dd1198ac6_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-arm/cmse-veneers.s`
Purpose: comprehensive CMSE veneer-generation matrix using macros for type/visibility mismatches. Role: under normal mode it defines valid veneer and entry-function layouts; under `CHECK_ERRORS` it deliberately creates invalid visibility/type/section setups so linker diagnostics can be checked.
