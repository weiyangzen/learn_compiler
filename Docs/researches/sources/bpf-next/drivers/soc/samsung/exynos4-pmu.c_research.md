# Research: sources/bpf-next/drivers/soc/samsung/exynos4-pmu.c

Source group: `group-003293-c7db378656bd`
Grouped report: `Docs/researches/groups/group-003293-c7db378656bd_research.md`

## `sources/bpf-next/drivers/soc/samsung/exynos4-pmu.c`
Purpose: PMU register tables for Exynos4210, Exynos4212, and Exynos4412.

Important symbols/configuration: `exynos4210_pmu_config[]` defines the baseline Exynos4 low-power register programming. `exynos4x12_pmu_config[]` adjusts for 4212/4412, adding ISP/coreblock and memory-option differences. `exynos4412_pmu_config[]` adds CORE2/CORE3-specific entries. The file exports three `struct exynos_pmu_data` objects: baseline 4210, 4212, and 4412 with extra config.

Dependencies/integration: Consumed by the common PMU driver when matching respective compatibles.

Risks/study notes: The visible logic is entirely declarative. Some comments flag register fields that “should be set other field”, indicating hardware nuances encoded by magic constants.
