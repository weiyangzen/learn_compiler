# Research: sources/bpf-next/arch/sh/kernel/cpu/sh3/probe.c

Source group: `group-000880-7b58c75baf2e`
Grouped report: `Docs/researches/groups/group-000880-7b58c75baf2e_research.md`

## `sources/bpf-next/arch/sh/kernel/cpu/sh3/probe.c`
- SH-3 CPU/cache probe routine using cache address-array behavior to distinguish shadowed 128-entry vs 256-entry cache implementations, then populating `boot_cpu_data`. It also conditionally programs `CCR3_REG` for SH7705 cache size variants.
- Dependencies are cache register definitions and uncached/cached transition helpers. Risk is obvious: this probes by mutating cache metadata directly, so ordering and restore behavior are critical.
