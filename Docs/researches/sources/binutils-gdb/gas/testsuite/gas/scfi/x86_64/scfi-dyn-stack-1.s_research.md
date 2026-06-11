# Research: sources/binutils-gdb/gas/testsuite/gas/scfi/x86_64/scfi-dyn-stack-1.s

Source group: `group-000264-572e7110b15a`
Grouped report: `Docs/researches/groups/group-000264-572e7110b15a_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/scfi/x86_64/scfi-dyn-stack-1.s`
Purpose: realistic dynamic-stack-allocation testcase. Symbols/config: `foo`; saves `%r13/%r12/%rbx`, loops allocating aligned dynamic chunks on `%rsp`, then restores from `%rbp`-relative position. Dependencies/integration: SCFI must tolerate temporary dynamic `%rsp` changes when `%rbp` anchors CFA. Risks/study: important real-world pattern.
