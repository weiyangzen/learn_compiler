# Research: sources/binutils-gdb/gas/testsuite/gas/scfi/x86_64/scfi-indirect-mov-2.s

Source group: `group-000264-572e7110b15a`
Grouped report: `Docs/researches/groups/group-000264-572e7110b15a_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/scfi/x86_64/scfi-indirect-mov-2.s`
Purpose: positive SCFI testcase for BP-relative indirect saves/restores. Symbols/config: `foo`; frame setup, `subq $16,%rsp`, stores `%rbx/%r12` at `-16/-8(%rbp)`, restores them, then tears down frame. Dependencies/integration: SCFI handling of FP-relative spill slots. Risks/study: clean baseline for indirect save/restore.
