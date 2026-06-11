# Research: sources/bpf-next/arch/arm/mach-rpc/fiq.S

Source group: `group-000709-778c7643123b`
Grouped report: `Docs/researches/groups/group-000709-778c7643123b_research.md`

## `sources/bpf-next/arch/arm/mach-rpc/fiq.S`
Default FIQ handler for RPC that masks FIQs through IOC and returns. It is a safety fallback installed by IRQ init, not a featureful handler.
