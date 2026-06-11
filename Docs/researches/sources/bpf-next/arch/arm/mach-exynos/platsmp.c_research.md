# Research: sources/bpf-next/arch/arm/mach-exynos/platsmp.c

Source group: `group-000698-d21abe143720`
Grouped report: `Docs/researches/groups/group-000698-d21abe143720_research.md`

## `sources/bpf-next/arch/arm/mach-exynos/platsmp.c`
- Purpose: SMP bring-up/hotplug support for non-MCPM Exynos systems using holding-pen release, PMU power control, SCU enablement, and boot-address programming.
- Important symbols: `exynos_pen_release`, `exynos_cpu_power_{down,up,state}()`, `exynos_cluster_power_{down,up,state}()`, `exynos_set/get_boot_addr()`, `exynos_boot_secondary()`, `exynos_smp_ops`.
- Dependencies/integration/risk: integrates with firmware ops when available and falls back to sysram/PMU boot registers; comment-marked “cargo culted” pen logic and mixed firmware/register boot paths deserve careful review during changes.
