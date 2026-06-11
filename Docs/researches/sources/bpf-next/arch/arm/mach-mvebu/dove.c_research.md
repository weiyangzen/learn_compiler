# Research: sources/bpf-next/arch/arm/mach-mvebu/dove.c

Source group: `group-000699-f1966e7fbbeb`
Grouped report: `Docs/researches/groups/group-000699-f1966e7fbbeb_research.md`

## `sources/bpf-next/arch/arm/mach-mvebu/dove.c`
- DT machine descriptor for Marvell Dove. It prints a SoC banner, optionally initializes Tauros2, initializes MBUS without coherency, and calls `dove_init_pmu()`.
- Study note: Dove is structurally separate from Armada-v7 even though it lives under `mach-mvebu`.
