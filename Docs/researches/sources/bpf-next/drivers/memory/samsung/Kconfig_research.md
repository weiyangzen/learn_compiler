# Research: sources/bpf-next/drivers/memory/samsung/Kconfig

Source group: `group-002275-5680cdcfbbcb`
Grouped report: `Docs/researches/groups/group-002275-5680cdcfbbcb_research.md`

## `sources/bpf-next/drivers/memory/samsung/Kconfig`
Purpose: Kconfig entry point for Samsung memory-controller-related drivers.

Important symbols/configuration:
- `SAMSUNG_MC` gates the subtree.
- `EXYNOS5422_DMC` builds the Exynos5422 dynamic memory controller DVFS driver; depends on devfreq/devfreq-event infrastructure and selects `DDR`.
- `EXYNOS_SROM` builds the SROM controller driver; mainly suspend/resume unless DT child configuration is supplied.

Dependencies/integration:
- `EXYNOS5422_DMC` depends on `DEVFREQ_GOV_SIMPLE_ONDEMAND`, `PM_DEVFREQ`, and `PM_DEVFREQ_EVENT`.
- `EXYNOS_SROM` is broader: either native Exynos ARM build or COMPILE_TEST with I/O memory.

Risks:
- Driver availability is strongly DT- and framework-dependent; enabling config without matching bindings or PM/devfreq support will not yield useful runtime behavior.

Study notes:
- This file explains the split: one driver is DVFS-heavy (`exynos5422-dmc.c`), the other is simpler bus/register configuration (`exynos-srom.c`).
