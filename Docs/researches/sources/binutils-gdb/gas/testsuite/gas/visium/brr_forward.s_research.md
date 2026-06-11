# Research: sources/binutils-gdb/gas/testsuite/gas/visium/brr_forward.s

Source group: `group-000271-82d7ef63ab5c`
Grouped report: `Docs/researches/groups/group-000271-82d7ef63ab5c_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/visium/brr_forward.s`
Purpose: negative range test for forward `brr` targets. Important symbols/configuration: first `brr tr,L1` should fit; second `brr tr,L2` should trigger `{ dg-error "out of range" }`. Dependencies/integration: complements backward-range testing. Risks/study: useful when auditing branch displacement limit calculations.
