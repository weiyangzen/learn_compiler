# Research: sources/binutils-gdb/gas/testsuite/gas/aarch64/movi.s

Source group: `group-000214-430e37987d2a`
Grouped report: `Docs/researches/groups/group-000214-430e37987d2a_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/movi.s`
Heavy positive coverage for AdvSIMD `movi`, generated recursively across huge immediate spaces and shift variants (`LSL`, `MSL`). It is important for immediate-encoding logic, but the macro recursion makes failures hard to triage without narrowing the generated case.
