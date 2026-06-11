# Research: sources/bpf-next/drivers/soc/samsung/exynos5250-pmu.c

Source group: `group-003293-c7db378656bd`
Grouped report: `Docs/researches/groups/group-003293-c7db378656bd_research.md`

## `sources/bpf-next/drivers/soc/samsung/exynos5250-pmu.c`
Purpose: Exynos5250-specific PMU tables plus custom initialization and powerdown pre-configuration.

Important symbols/configuration: `exynos5250_pmu_config[]` is the SoC register/value matrix. `exynos5250_pmu_init()` clears watchdog-reset masking so PMU honors WDT reset requests. `exynos5_powerdown_conf()` enables both `SC_FEEDBACK` and `SC_COUNTER`, sets `SKIP_DEACTIVATE_ACEACP_IN_PWDN`, and disables WFI/WFE handling in selected option registers before low-power entry.

Dependencies/integration: Exported as `exynos5250_pmu_data`.

Risks/study notes: Like other PMU data files, this is mostly hardware policy encoded as constants. The explicit watchdog-reset handling is a notable behavior difference from some other generations.
