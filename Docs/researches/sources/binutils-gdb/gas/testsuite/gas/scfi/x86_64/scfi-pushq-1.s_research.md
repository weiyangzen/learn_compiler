# Research: sources/binutils-gdb/gas/testsuite/gas/scfi/x86_64/scfi-pushq-1.s

Source group: `group-000264-572e7110b15a`
Grouped report: `Docs/researches/groups/group-000264-572e7110b15a_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/scfi/x86_64/scfi-pushq-1.s`
Purpose: positive SCFI testcase covering many legal `pushq` forms. Symbols/config: `foo`; pushes register, memory, large immediate, segment registers, flags. Dependencies/integration: SCFI must increment CFA offset correctly regardless of push source kind. Risks/study: broad push inventory.
