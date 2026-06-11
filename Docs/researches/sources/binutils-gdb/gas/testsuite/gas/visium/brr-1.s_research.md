# Research: sources/binutils-gdb/gas/testsuite/gas/visium/brr-1.s

Source group: `group-000271-82d7ef63ab5c`
Grouped report: `Docs/researches/groups/group-000271-82d7ef63ab5c_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/visium/brr-1.s`
Purpose: branch-relative form test with repeated local/absolute targets and delay-slot bodies. Important symbols: `foo`; `brr tr,foo`, `brr tr,0`, trailing `brr fa,.`. Dependencies/integration: useful for verifying relocation/disassembly of short branches. Risks/study: `brr-1.s` and `brr-2.s` are identical inputs, so differences likely live in external expected files/options.
