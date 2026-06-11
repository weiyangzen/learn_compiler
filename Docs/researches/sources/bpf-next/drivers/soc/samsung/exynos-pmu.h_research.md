# Research: sources/bpf-next/drivers/soc/samsung/exynos-pmu.h

Source group: `group-003293-c7db378656bd`
Grouped report: `Docs/researches/groups/group-003293-c7db378656bd_research.md`

## `sources/bpf-next/drivers/soc/samsung/exynos-pmu.h`
Purpose: Shared PMU metadata and helper declarations.

Important symbols/configuration: `struct exynos_pmu_conf` describes one register offset and per-system-powerdown values. `struct exynos_pmu_data` bundles optional config tables, secure-regmap policy, CPU hotplug quirk flag, init/powerdown callbacks, and access tables. Header declares exported SoC PMU data objects plus secure-regmap helper functions.

Dependencies/integration: Consumed by the common PMU driver and SoC-specific PMU data files.

Risks/study notes: The common driver treats missing fields as optional; individual SoC data files define only the pieces they need.
