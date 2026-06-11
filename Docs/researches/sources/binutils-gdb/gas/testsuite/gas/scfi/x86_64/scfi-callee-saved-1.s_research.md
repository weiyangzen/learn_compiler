# Research: sources/binutils-gdb/gas/testsuite/gas/scfi/x86_64/scfi-callee-saved-1.s

Source group: `group-000264-572e7110b15a`
Grouped report: `Docs/researches/groups/group-000264-572e7110b15a_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/scfi/x86_64/scfi-callee-saved-1.s`
Purpose: positive SCFI testcase for simple callee-saved push/pop restore tracking. Symbols/config: `foo`; pushes `%rax`, `%rbx`, `%rbp`, then pops/restores them with matching CFI. Dependencies/integration: core save/restore recognition. Risks/study: straightforward baseline.
