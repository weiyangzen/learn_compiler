# Research: sources/binutils-gdb/gas/testsuite/gas/scfi/x86_64/scfi-unsupported-2.s

Source group: `group-000264-572e7110b15a`
Grouped report: `Docs/researches/groups/group-000264-572e7110b15a_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/scfi/x86_64/scfi-unsupported-2.s`
Purpose: unsupported-pattern testcase for SP manipulation without FP-based CFA. Symbols/config: `foo`; `addq %rax,%rsp`, then `push %rdi`, `leave`. Dependencies/integration: SCFI should reject arbitrary `%rsp` arithmetic when CFA is SP-based. Risks/study: clear minimal failure.
