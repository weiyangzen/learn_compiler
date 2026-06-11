# Research: sources/binutils-gdb/gas/testsuite/gas/scfi/x86_64/scfi-indirect-mov-3.s

Source group: `group-000264-572e7110b15a`
Grouped report: `Docs/researches/groups/group-000264-572e7110b15a_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/scfi/x86_64/scfi-indirect-mov-3.s`
Purpose: positive SCFI testcase for SP-relative indirect saves/restores while FP anchors the CFA. Symbols/config: `foo`; after allocating 16 bytes, stores `%rbx/%r12` at `(%rsp)` and `8(%rsp)`, later restores them. Dependencies/integration: SCFI must reconcile SP-relative slots using known CFA offset. Risks/study: complements BP-relative variant.
