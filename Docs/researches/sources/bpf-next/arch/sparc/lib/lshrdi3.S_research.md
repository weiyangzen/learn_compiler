# Research: sources/bpf-next/arch/sparc/lib/lshrdi3.S

Source group: `group-000894-3a127dde5018`
Grouped report: `Docs/researches/groups/group-000894-3a127dde5018_research.md`

## `sources/bpf-next/arch/sparc/lib/lshrdi3.S`
Implements logical right shift of a 64-bit value (`__lshrdi3`) for compiler-generated code. It distinguishes shifts crossing the 32-bit boundary and assembles result halves manually. Integration is pure runtime support.
