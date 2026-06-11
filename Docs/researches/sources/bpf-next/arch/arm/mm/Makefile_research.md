# Research: sources/bpf-next/arch/arm/mm/Makefile

Source group: `group-000713-a87269b3b489`
Grouped report: `Docs/researches/groups/group-000713-a87269b3b489_research.md`

## `sources/bpf-next/arch/arm/mm/Makefile`
Build manifest for ARM MM objects, mapping Kconfig selections to concrete abort, cache, TLB, proc, and outer-cache implementation files. Important selectors are `CONFIG_CPU_ABRT_*`, `CONFIG_CPU_CACHE_*`, `CONFIG_CPU_TLB_*`, per-CPU `CONFIG_CPU_*`, and outer-cache/PMU configs like `CONFIG_CACHE_L2X0` and `CONFIG_CACHE_L2X0_PMU`; `KASAN_SANITIZE_* := n` exempts some low-level objects from KASAN instrumentation. It integrates the Kconfig matrix into the final image by choosing exactly one or a few backend implementations per architectural capability. Risk/study note: this file is the authoritative dispatch table for which low-level backend actually lands in the kernel, so any research on runtime behavior should verify the matching Kconfig path here.
