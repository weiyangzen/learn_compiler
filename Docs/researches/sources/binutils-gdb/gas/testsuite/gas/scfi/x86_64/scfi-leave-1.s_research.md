# Research: sources/binutils-gdb/gas/testsuite/gas/scfi/x86_64/scfi-leave-1.s

Source group: `group-000264-572e7110b15a`
Grouped report: `Docs/researches/groups/group-000264-572e7110b15a_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/scfi/x86_64/scfi-leave-1.s`
Purpose: positive SCFI testcase for `leave` with saved callee-saved register. Symbols/config: `foo`; standard frame, extra push/pop of `%rbx`, `leave`, `ret`. Dependencies/integration: x86 macro-instruction modeling in SCFI. Risks/study: baseline counterpart to `enter-1.s`.
