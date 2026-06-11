# Research: sources/binutils-gdb/gas/testsuite/gas/xtensa/weak-call.s

Source group: `group-000271-82d7ef63ab5c`
Grouped report: `Docs/researches/groups/group-000271-82d7ef63ab5c_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/xtensa/weak-call.s`
Purpose: weak-symbol call handling test under `.begin no-longcalls`. Important symbols: weak defs `weakdef`, `weakref`; `call8` before and after label definition. Dependencies/integration: checks how assembler treats weak call targets without longcall expansion. Risks/study: ABI-facing symbol-binding edge case.
