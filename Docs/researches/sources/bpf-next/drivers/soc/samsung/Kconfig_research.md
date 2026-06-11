# Research: sources/bpf-next/drivers/soc/samsung/Kconfig

Source group: `group-003293-c7db378656bd`
Grouped report: `Docs/researches/groups/group-003293-c7db378656bd_research.md`

## `sources/bpf-next/drivers/soc/samsung/Kconfig`
Purpose: Kconfig menu for Samsung/Exynos SoC helper drivers.

Important symbols/configuration: `EXYNOS_CHIPID`, `EXYNOS_USI`, and `EXYNOS_PMU` are the main drivers; ARM-only helpers are split into `EXYNOS_ASV_ARM` and `EXYNOS_PMU_ARM_DRIVERS`. Additional options cover PM memory CRC checking and `EXYNOS_REGULATOR_COUPLER`.

Dependencies/integration: Several symbols select `MFD_SYSCON`, `SOC_BUS`, `MFD_CORE`, or `REGMAP_MMIO`. Defaults are architecture-aware, especially for Exynos ARM64.

Risks/study notes: `SAMSUNG_PM_CHECK` can be expensive by design. `EXYNOS_ASV_ARM` and `EXYNOS_PMU_ARM_DRIVERS` are intentionally excluded on ARMv8.
