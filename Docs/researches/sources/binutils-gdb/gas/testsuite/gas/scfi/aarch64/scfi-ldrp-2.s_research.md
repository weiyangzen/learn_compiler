# Research: sources/binutils-gdb/gas/testsuite/gas/scfi/aarch64/scfi-ldrp-2.s

Source group: `group-000264-572e7110b15a`
Grouped report: `Docs/researches/groups/group-000264-572e7110b15a_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/scfi/aarch64/scfi-ldrp-2.s`
Purpose: positive SCFI testcase for post-indexed `ldr` restoring frame records. Symbols/config: `foo`; after switching to SP-based CFA, `ldr x29,[sp],8` and `ldr x30,[sp],120` update offsets. Dependencies/integration: SCFI must update CFA offset after post-indexed loads. Risks/study: targeted writeback restore case.
