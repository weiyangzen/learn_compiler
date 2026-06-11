# Research: sources/binutils-gdb/gas/testsuite/gas/scfi/x86_64/scfi-sub-2.s

Source group: `group-000264-572e7110b15a`
Grouped report: `Docs/researches/groups/group-000264-572e7110b15a_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/scfi/x86_64/scfi-sub-2.s`
Purpose: SCFI testcase where register-based SP manipulation is allowed after switching to FP-based tracking, while other `sub` forms should simply translate without issue. Symbols/config: `foo`; frame setup, `subq %rax,%rsp`, later `addq %rax,%rsp`, memory subtracts, `leave`. Dependencies/integration: CFA model versus generic ginsn translation. Risks/study: comments clearly split supported and irrelevant behaviors.
