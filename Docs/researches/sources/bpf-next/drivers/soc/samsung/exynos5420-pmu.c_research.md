# Research: sources/bpf-next/drivers/soc/samsung/exynos5420-pmu.c

Source group: `group-003294-d20f7a4b1493`
Grouped report: `Docs/researches/groups/group-003294-d20f7a4b1493_research.md`

## `sources/bpf-next/drivers/soc/samsung/exynos5420-pmu.c`
- Purpose/integration: Exynos5420-specific PMU backend; `exynos5420_pmu_config[]` is the suspend-state register script for AFTR/LPA/SLEEP, `exynos5420_list_disable_pmu_reg[]` pre-clears selected local block CMU registers, and `exynos5420_pmu_data` plugs this SoC into the shared Exynos PMU framework.
- Key details/risks: `exynos5420_powerdown_conf()` stores current cluster affinity in `EXYNOS_IROM_DATA2` for correct wake cluster; `exynos5420_pmu_init()` disables L2 retention, masks ATB-related LPI paths, sets ACE/ACP skip-deactivate bits, tunes reset/wakeup spread registers, and enables `EXYNOS5420_USE_STANDBY_WFI_ALL`. Heavy use of raw register writes and magic constants means table drift or wrong register definitions would directly break suspend/resume or cluster wake behavior.
