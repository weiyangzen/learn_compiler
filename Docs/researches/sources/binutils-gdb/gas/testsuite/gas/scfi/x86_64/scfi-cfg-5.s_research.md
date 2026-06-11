# Research: sources/binutils-gdb/gas/testsuite/gas/scfi/x86_64/scfi-cfg-5.s

Source group: `group-000264-572e7110b15a`
Grouped report: `Docs/researches/groups/group-000264-572e7110b15a_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/scfi/x86_64/scfi-cfg-5.s`
Purpose: compact CFG testcase with duplicated epilogue and explicit remember/restore state. Symbols/config: `foo`; branches between `.L1` and `.L2`, one path calls `bar` before return. Dependencies/integration: state restoration across branch reconvergence. Risks/study: small but representative.
