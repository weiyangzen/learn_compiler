# Research: sources/bpf-next/arch/csky/kernel/perf_event.c

Source group: `group-000745-e2a23f0cd4d4`
Grouped report: `Docs/researches/groups/group-000745-e2a23f0cd4d4_research.md`

## `sources/bpf-next/arch/csky/kernel/perf_event.c`
Full PMU driver for C-SKY. It defines register accessor macros (`cprgr/cpwgr/cprcr/cpwcr`), dozens of raw counter read/write functions, generic/cache/raw event maps, event-period management, overflow IRQ handling, CPU hotplug hooks, DT probing (`compatible = "csky,csky-pmu"`), and PMU registration. This is the most hardware-specific performance file; risks include event-map correctness across CK810 vs others, shared global `csky_pmu.hpcr` configuration being overwritten per-event init, and dependence on one interrupt line for all counters.
