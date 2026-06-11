# Research: sources/binutils-gdb/gas/testsuite/gas/scfi/aarch64/scfi-ldrp-1.s

Source group: `group-000264-572e7110b15a`
Grouped report: `Docs/researches/groups/group-000264-572e7110b15a_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/scfi/aarch64/scfi-ldrp-1.s`
Purpose: positive SCFI testcase for many `ldp/ldr` restore patterns of callee-saved GPRs. Symbols/config: `foo`; saves `x19..x27` after frame setup, later restores them with matching `.cfi_restore`s. Dependencies/integration: SCFI recognition of stack-based restores via pair and scalar loads. Risks/study: key baseline for AArch64 callee-save restoration.
