# Research: sources/bpf-next/arch/arm/lib/bswapsdi2.S

Source group: `group-000696-1236501a94fe`
Grouped report: `Docs/researches/groups/group-000696-1236501a94fe_research.md`

## `sources/bpf-next/arch/arm/lib/bswapsdi2.S`
Provides byte-swap helpers `__bswapsi2` and `__bswapdi2`, using `rev` on ARMv6+ and manual rotate/xor sequences on older cores. This is compiler/libgcc-style support code used where the compiler lowers byte swaps into runtime calls.
