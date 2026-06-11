# Research: sources/binutils-gdb/gas/testsuite/gas/scfi/aarch64/scfi-strp-1.s

Source group: `group-000264-572e7110b15a`
Grouped report: `Docs/researches/groups/group-000264-572e7110b15a_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/scfi/aarch64/scfi-strp-1.s`
Purpose: positive SCFI testcase for `str/stp` save patterns plus unrelated stores that must not create CFI save records. Symbols/config: `foo`; saves x29/x30 and x19..x27, then stores `w0/wzr` as non-callee-save data. Dependencies/integration: SCFI must distinguish callee-saved register spills from arbitrary stack stores. Risks/study: especially useful for false-positive avoidance.
