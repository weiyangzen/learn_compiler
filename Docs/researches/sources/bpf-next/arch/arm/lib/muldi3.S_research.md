# Research: sources/bpf-next/arch/arm/lib/muldi3.S

Source group: `group-000696-1236501a94fe`
Grouped report: `Docs/researches/groups/group-000696-1236501a94fe_research.md`

## `sources/bpf-next/arch/arm/lib/muldi3.S`
Implements 64-bit multiply (`__muldi3`, `__aeabi_lmul`) using partial 16-bit decomposition and `mul`/`mla`. This is compiler-runtime support code for 64-bit arithmetic on 32-bit ARM.
