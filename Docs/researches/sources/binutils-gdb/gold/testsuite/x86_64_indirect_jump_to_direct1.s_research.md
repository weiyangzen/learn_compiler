# Research: sources/binutils-gdb/gold/testsuite/x86_64_indirect_jump_to_direct1.s

Source group: `group-000449-b62f7925a08d`
Grouped report: `Docs/researches/groups/group-000449-b62f7925a08d_research.md`

## `sources/binutils-gdb/gold/testsuite/x86_64_indirect_jump_to_direct1.s`
- Purpose: fixture with `jmp *foo@GOTPCREL(%rip)`.
- Symbols/config: `foo`, `main`. Integration: linker should relax indirect GOT jump to direct jump. Risk/study: paired with call fixture to cover both control transfers.
