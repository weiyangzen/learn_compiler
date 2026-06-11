# Research: sources/bpf-next/drivers/perf/amlogic/Makefile

Source group: `group-002967-448983bcad4c`
Grouped report: `Docs/researches/groups/group-002967-448983bcad4c_research.md`

## `sources/bpf-next/drivers/perf/amlogic/Makefile`
Purpose: Kbuild rules for the Amlogic perf PMU subdirectory.

Important symbols/configuration: `obj-$(CONFIG_MESON_DDR_PMU) += meson_ddr_pmu_g12.o`; that composite object is linked from `meson_ddr_pmu_core.o` and `meson_g12_ddr_pmu.o`.

Dependencies: `CONFIG_MESON_DDR_PMU`.

Integration role: ties the generic core and G12-family hardware backend into one module/object.

Risks: none beyond standard build wiring.

Study notes: this immediately tells you the architecture split: generic perf/core logic in one file, SoC-specific register implementation in another.
