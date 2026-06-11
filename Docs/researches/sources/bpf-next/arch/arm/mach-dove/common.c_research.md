# Research: sources/bpf-next/arch/arm/mach-dove/common.c

Source group: `group-000697-9f2083da78ed`
Grouped report: `Docs/researches/groups/group-000697-9f2083da78ed_research.md`

## `sources/bpf-next/arch/arm/mach-dove/common.c`
- Purpose and role: main Dove SoC support: static maps, clock tree/gating, peripheral init helpers, timers, MBUS windows, PMU domain init, watchdog device, and restart.
- Key symbols/config: `dove_map_io()`, `dove_clk_init()`, many `dove_*_init()` device helpers, `dove_setup_cpu_wins()`, `dove_init()`, `dove_restart()`, plus PMU domain descriptors.
- Dependencies, risks, study notes: depends heavily on `plat-orion` and MVEBU MBUS helpers. This file is the integration hub; study clock registration, MBUS window setup, and which peripherals are platform devices versus `orion_*` registrations.
