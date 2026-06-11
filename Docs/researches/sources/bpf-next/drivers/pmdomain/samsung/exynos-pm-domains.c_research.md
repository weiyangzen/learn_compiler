# Research: sources/bpf-next/drivers/pmdomain/samsung/exynos-pm-domains.c

Source group: `group-003097-cdf1a955fcba`
Grouped report: `Docs/researches/groups/group-003097-cdf1a955fcba_research.md`

## `sources/bpf-next/drivers/pmdomain/samsung/exynos-pm-domains.c`
Purpose: Exynos generic PM-domain driver wrapping simple local-power control/status registers into genpd objects. Important symbols: `struct exynos_pm_domain`, `struct exynos_pm_domain_config`, common power routine `exynos_pd_power()`, per-compatible configs `exynos4210_cfg` and `exynos5433_cfg`, `exynos_get_domain_name()`, and `exynos_pd_probe()`. Dependencies/integration: DT match provides per-SoC `local_pwr_cfg`, MMIO at node resource 0, genpd simple provider registration, optional parent-child subdomain linkage via `power-domains` phandle, and runtime PM enablement. Risks/study notes: power transition logic is intentionally simple but timeout-based; the Exynos4210 boot quirk forcibly powers domains off during probe on ARM builds.
