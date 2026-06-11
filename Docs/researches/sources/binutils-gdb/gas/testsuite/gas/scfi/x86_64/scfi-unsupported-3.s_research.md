# Research: sources/binutils-gdb/gas/testsuite/gas/scfi/x86_64/scfi-unsupported-3.s

Source group: `group-000264-572e7110b15a`
Grouped report: `Docs/researches/groups/group-000264-572e7110b15a_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/scfi/x86_64/scfi-unsupported-3.s`
Purpose: unsupported-pattern testcase for direct `movq %rax,%rsp` without FP-based tracking. Symbols/config: `foo`; move to `%rsp`, `push`, `leave`, `ret`. Dependencies/integration: SCFI must reject untraceable SP assignment. Risks/study: minimal failure pattern.
