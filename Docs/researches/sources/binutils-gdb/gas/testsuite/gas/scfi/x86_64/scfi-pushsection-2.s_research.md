# Research: sources/binutils-gdb/gas/testsuite/gas/scfi/x86_64/scfi-pushsection-2.s

Source group: `group-000264-572e7110b15a`
Grouped report: `Docs/researches/groups/group-000264-572e7110b15a_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/scfi/x86_64/scfi-pushsection-2.s`
Purpose: `.pushsection` testcase where nested code is not marked as a function for SCFI. Symbols/config: outer `foo` has CFI; inner `.text2` block lacks active `.cfi_startproc` and should not contribute ginsns to `foo`. Dependencies/integration: section isolation in SCFI analysis. Risks/study: complementary negative/inert case.
