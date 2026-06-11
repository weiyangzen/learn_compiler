# Research: sources/bpf-next/arch/arm/mach-pxa/standby.S

Source group: `group-000709-778c7643123b`
Grouped report: `Docs/researches/groups/group-000709-778c7643123b_research.md`

## `sources/bpf-next/arch/arm/mach-pxa/standby.S`
Contains PXA standby entry code: `pxa_cpu_standby` for PXA27x and a more elaborate DDR/DMEMC sequence for PXA3xx standby resume preparation. This is tightly coupled to uncached physical mappings and power-controller coprocessor instructions; study it alongside suspend call sites because failures here are silent and catastrophic.
