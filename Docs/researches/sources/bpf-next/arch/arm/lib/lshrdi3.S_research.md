# Research: sources/bpf-next/arch/arm/lib/lshrdi3.S

Source group: `group-000696-1236501a94fe`
Grouped report: `Docs/researches/groups/group-000696-1236501a94fe_research.md`

## `sources/bpf-next/arch/arm/lib/lshrdi3.S`
Implements logical right shift on 64-bit values for `__lshrdi3` and `__aeabi_llsr`. Like the other `di3` helpers, it is endian-aware and handles cross-word shifts around the 32-bit boundary.
