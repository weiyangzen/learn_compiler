# Research: sources/binutils-gdb/gas/testsuite/gas/scfi/x86_64/scfi-unsupported-4.s

Source group: `group-000264-572e7110b15a`
Grouped report: `Docs/researches/groups/group-000264-572e7110b15a_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/scfi/x86_64/scfi-unsupported-4.s`
Purpose: unsupported-pattern testcase where FP-based tracking exists but `%rsp` is clobbered before a subsequent callee-save push. Symbols/config: `foo`; normal frame setup, `movq %rax,%rsp`, then `push %rbx`. Dependencies/integration: SCFI should reject because later stack save cannot be located reliably. Risks/study: good subtle limitation case.
