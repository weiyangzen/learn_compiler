# Research: sources/binutils-gdb/gold/testsuite/hidden_test.sh

Source group: `group-000448-8e6707d07345`
Grouped report: `Docs/researches/groups/group-000448-8e6707d07345_research.md`

## `sources/binutils-gdb/gold/testsuite/hidden_test.sh`
Purpose: regression oracle for hidden/internal symbol handling. It asserts `hidden_test.err` does not mention `main_default`, `main_protected`, `main_hidden`, or `main_internal`, and `hidden_test.syms` omits hidden/internal names from the dynamic table; integration is to verify gold no longer errors on these references and suppresses export. Risk/study: comments mention older expected behavior, so this captures a bugfix rather than the historical rule.
