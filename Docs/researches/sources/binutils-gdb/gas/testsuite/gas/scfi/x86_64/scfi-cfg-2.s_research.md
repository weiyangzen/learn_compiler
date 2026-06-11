# Research: sources/binutils-gdb/gas/testsuite/gas/scfi/x86_64/scfi-cfg-2.s

Source group: `group-000264-572e7110b15a`
Grouped report: `Docs/researches/groups/group-000264-572e7110b15a_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/scfi/x86_64/scfi-cfg-2.s`
Purpose: CFG testcase for a function ending in non-returning call (`exit`). Symbols/config: `main`; standard frame, `call foo`, then `call exit`, no `ret`. Dependencies/integration: SCFI/CFG should accept functions without terminal return instruction. Risks/study: useful non-returning control-flow case.
