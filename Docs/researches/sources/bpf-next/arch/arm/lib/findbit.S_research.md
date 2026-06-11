# Research: sources/bpf-next/arch/arm/lib/findbit.S

Source group: `group-000696-1236501a94fe`
Grouped report: `Docs/researches/groups/group-000696-1236501a94fe_research.md`

## `sources/bpf-next/arch/arm/lib/findbit.S`
Provides `_find_first_{,zero_}bit_{le,be}` and `_find_next_{,zero_}bit_{le,be}` primitives, with endian-sensitive bit order handling and faster `rbit+clz` on ARMv7. The macro structure separates first/next scanning and set/zero inversion; integration role is bitmap scanning for the generic kernel bitops layer, and the exclusive-size semantics are explicitly preserved.
