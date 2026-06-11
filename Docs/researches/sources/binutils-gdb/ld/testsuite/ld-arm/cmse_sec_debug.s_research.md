# Research: sources/binutils-gdb/ld/testsuite/ld-arm/cmse_sec_debug.s

Source group: `group-000499-222dd1198ac6`
Grouped report: `Docs/researches/groups/group-000499-222dd1198ac6_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-arm/cmse_sec_debug.s`
Purpose: secure-entry function with rich DWARF/debug sections. Key symbol: `SecureLED_On` aliased to `__acle_se_SecureLED_On` and ending with `bxns lr`; role is to test that CMSE handling and secure-entry symbols do not break debug-section relocation/range emission.
