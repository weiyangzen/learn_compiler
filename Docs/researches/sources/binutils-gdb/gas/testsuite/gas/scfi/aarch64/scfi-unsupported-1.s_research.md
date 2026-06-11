# Research: sources/binutils-gdb/gas/testsuite/gas/scfi/aarch64/scfi-unsupported-1.s

Source group: `group-000264-572e7110b15a`
Grouped report: `Docs/researches/groups/group-000264-572e7110b15a_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/scfi/aarch64/scfi-unsupported-1.s`
Purpose: unsupported-pattern testcase for dynamic stack allocation via register value. Symbols/config: `foo`; `mov x16,4384`, `sub sp,sp,x16`, later `add sp,sp,x16`. Dependencies/integration: current SCFI lacks dataflow to prove stack size from register-held constants. Risks/study: comments clearly state the limitation.
