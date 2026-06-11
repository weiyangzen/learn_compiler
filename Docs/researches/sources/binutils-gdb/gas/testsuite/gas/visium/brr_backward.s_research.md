# Research: sources/binutils-gdb/gas/testsuite/gas/visium/brr_backward.s

Source group: `group-000271-82d7ef63ab5c`
Grouped report: `Docs/researches/groups/group-000271-82d7ef63ab5c_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/visium/brr_backward.s`
Purpose: negative range test for backward `brr` targets. Important symbols/configuration: large `.rept` blocks at `L1`/`L2`; second `brr tr,L2` carries `{ dg-error "out of range" }`. Dependencies/integration: checks exact branch reach computation. Risks/study: precise off-by-one coverage because first case is accepted and second rejected.
