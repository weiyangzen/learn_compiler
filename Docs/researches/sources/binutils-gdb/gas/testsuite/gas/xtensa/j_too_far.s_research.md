# Research: sources/binutils-gdb/gas/testsuite/gas/xtensa/j_too_far.s

Source group: `group-000271-82d7ef63ab5c`
Grouped report: `Docs/researches/groups/group-000271-82d7ef63ab5c_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/xtensa/j_too_far.s`
Purpose: long-range jump test. Important symbols: `entry a5,16`, `j too_far`, `.fill 150000`, label `too_far`. Dependencies/integration: stresses jump relaxation or diagnostic generation when target exceeds direct jump reach. Risks/study: pure range testcase.
