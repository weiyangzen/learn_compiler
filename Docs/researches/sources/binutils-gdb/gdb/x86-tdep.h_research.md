# Research: sources/binutils-gdb/gdb/x86-tdep.h

Source group: `group-000403-a0674f51b788`
Grouped report: `Docs/researches/groups/group-000403-a0674f51b788_research.md`

## `sources/binutils-gdb/gdb/x86-tdep.h`
- Purpose: declarations for shared x86 target-dependent helpers.
- Important symbols: SSP supply/collect helpers and `x86_in_indirect_branch_thunk`.
- Dependencies/integration: included by Linux nat code and any architecture code that needs thunk detection or SSP register plumbing.
- Risks: none beyond the implementation caveats in `x86-tdep.c`.
- Study notes: contract-only header.
