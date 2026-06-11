# Research: sources/binutils-gdb/gold/testsuite/x86_64_indirect_call_to_direct1.s

Source group: `group-000449-b62f7925a08d`
Grouped report: `Docs/researches/groups/group-000449-b62f7925a08d_research.md`

## `sources/binutils-gdb/gold/testsuite/x86_64_indirect_call_to_direct1.s`
- Purpose: fixture with `call *foo@GOTPCREL(%rip)`.
- Symbols/config: `foo`, `main`. Integration: linker should relax indirect GOT call to direct call in suitable mode. Risk/study: minimal by design.
