# Research: sources/bpf-next/arch/arm/mach-exynos/mcpm-exynos.c

Source group: `group-000698-d21abe143720`
Grouped report: `Docs/researches/groups/group-000698-d21abe143720_research.md`

## `sources/bpf-next/arch/arm/mach-exynos/mcpm-exynos.c`
- Purpose: MCPM platform support for Exynos5420/5800 big.LITTLE systems, including CPU/cluster power sequencing, coherency teardown, and resume entry-point setup.
- Important symbols: `exynos_power_ops`, `exynos_cpu_powerup()/powerdown_prepare()`, `exynos_cluster_cache_disable()`, `exynos_mcpm_setup_entry_point()`, `exynos_mcpm_init()`, `exynos_v7_exit_coherency_flush` macro.
- Dependencies/integration/risk: depends on CCI, PMU MMIO, non-secure sysram, `mcpm_*` APIs, and secure firmware detection; erratum-sensitive inline assembly and cluster-number assumptions are high-risk low-level code.
