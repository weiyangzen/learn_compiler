# Research: sources/bpf-next/drivers/soc/samsung/Makefile

Source group: `group-003293-c7db378656bd`
Grouped report: `Docs/researches/groups/group-003293-c7db378656bd_research.md`

## `sources/bpf-next/drivers/soc/samsung/Makefile`
Purpose: Build composition for Samsung SoC support.

Important symbols/configuration: `exynos_chipid.o` is a composite of `exynos-chipid.o` and `exynos-asv.o`; `exynos_pmu.o` is a composite of `exynos-pmu.o` and `gs101-pmu.o`. Legacy ARM PMU objects are built separately under `CONFIG_EXYNOS_PMU_ARM_DRIVERS`.

Dependencies/integration: Mirrors the Kconfig split between common, ARM-specific, and feature-specific sources.

Risks/study notes: Composite objects mean interfaces between `exynos-chipid.c` and `exynos-asv.c`, and between `exynos-pmu.c` and SoC PMU data files, are intra-module contracts rather than exported-module APIs.
