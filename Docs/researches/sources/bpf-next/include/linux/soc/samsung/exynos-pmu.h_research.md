# Research: sources/bpf-next/include/linux/soc/samsung/exynos-pmu.h

Source group: `group-003813-b8b924539ea2`
Grouped report: `Docs/researches/groups/group-003813-b8b924539ea2_research.md`

## `sources/bpf-next/include/linux/soc/samsung/exynos-pmu.h`
- Purpose: Exynos PMU access API and powerdown mode enum.
- Important symbols: `enum sys_powerdown`, `exynos_sys_powerdown_conf()`, and PMU regmap getters, including phandle-based lookup, with `CONFIG_EXYNOS_PMU` stubs.
- Dependencies/integration: callers configure PMU low-power mode globally and optionally fetch regmaps for direct PMU register programming.
- Risks/study notes: `exynos_sys_powerdown_conf()` is declared unconditionally, so there is an always-present implementation requirement unlike the regmap accessors.
