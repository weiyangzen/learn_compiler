# Research: sources/bpf-next/drivers/soc/samsung/exynos3250-pmu.c

Source group: `group-003293-c7db378656bd`
Grouped report: `Docs/researches/groups/group-003293-c7db378656bd_research.md`

## `sources/bpf-next/drivers/soc/samsung/exynos3250-pmu.c`
Purpose: Exynos3250-specific PMU powerdown tables and setup hooks.

Important symbols/configuration: `exynos3250_pmu_config[]` is a large register/value matrix indexed by `SYS_AFTR`, wake-AFTR, and sleep. `exynos3250_powerdown_conf_extra()` enables `SC_FEEDBACK`, disables `SC_COUNTER`, and programs duration registers for full sleep. `exynos3250_pmu_init()` sets ACE/ACP skip behavior, enables standby-WFI sequencing, and asserts `PS_HOLD`.

Dependencies/integration: Exposed as `exynos3250_pmu_data` to the common PMU driver.

Risks/study notes: These tables are hardware-sequencing data rather than code logic; wrong entries would break suspend/resume or reset behavior. Comments note feedback/counter semantics that matter when comparing with other Exynos generations.
