# Research: sources/binutils-gdb/gas/testsuite/gas/scfi/aarch64/scfi-strp-2.s

Source group: `group-000264-572e7110b15a`
Grouped report: `Docs/researches/groups/group-000264-572e7110b15a_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/scfi/aarch64/scfi-strp-2.s`
Purpose: SCFI testcase for post-indexed store that corrupts the stack layout in unusual ways. Symbols/config: `foo`; `str x27,[sp],80` after frame setup, then normal frame teardown. Dependencies/integration: SCFI should handle or conservatively interpret SP-changing stores when CFA is FP-based. Risks/study: intentionally odd, comment notes it is “only for testing purposes”.
