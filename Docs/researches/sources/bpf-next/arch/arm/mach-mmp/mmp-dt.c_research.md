# Research: sources/bpf-next/arch/arm/mach-mmp/mmp-dt.c

Source group: `group-000699-f1966e7fbbeb`
Grouped report: `Docs/researches/groups/group-000699-f1966e7fbbeb_research.md`

## `sources/bpf-next/arch/arm/mach-mmp/mmp-dt.c`
- DT machine descriptors for PXA168 and PXA910. Shared `mmp_init_time()` optionally initializes Tauros2 cache, then initializes clocks and probes timers.
- Study note: visible board matching is board-level (`mrvl,pxa168-aspenite`, `mrvl,pxa910-dkb`), not just SoC-level.
