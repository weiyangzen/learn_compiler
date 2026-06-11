# Research: sources/bpf-next/arch/sh/kernel/cpu/clock-cpg.c

Source group: `group-000879-2584f21b3bdb`
Grouped report: `Docs/researches/groups/group-000879-2584f21b3bdb_research.md`

## `sources/bpf-next/arch/sh/kernel/cpu/clock-cpg.c`
Legacy CPG clock bootstrap for simple SH platforms. It defines four root clocks (`master`, `peripheral`, `bus`, `cpu`), registers them via `arch_init_clk_ops()`, installs lookup aliases, and defaults `arch_clk_init()` to this path unless a CPU backend overrides it; ordering of `onchip_clocks[]` is explicitly significant.
