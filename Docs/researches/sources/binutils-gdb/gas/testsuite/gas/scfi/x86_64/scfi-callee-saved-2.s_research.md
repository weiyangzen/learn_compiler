# Research: sources/binutils-gdb/gas/testsuite/gas/scfi/x86_64/scfi-callee-saved-2.s

Source group: `group-000264-572e7110b15a`
Grouped report: `Docs/researches/groups/group-000264-572e7110b15a_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/scfi/x86_64/scfi-callee-saved-2.s`
Purpose: SCFI testcase showing that extra pushes of already-live callee-saved regs should not create new save records. Symbols/config: `foo`; saves `%r12/%r13`, mutates `%r13`, pushes `%r13` and `%rax`, later adjusts `%rsp` and pops canonical restores. Dependencies/integration: save-stack model must track the original callee-save location, not every push. Risks/study: subtle false-positive avoidance case.
