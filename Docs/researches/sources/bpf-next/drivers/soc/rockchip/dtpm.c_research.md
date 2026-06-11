# Research: sources/bpf-next/drivers/soc/rockchip/dtpm.c

Source group: `group-003293-c7db378656bd`
Grouped report: `Docs/researches/groups/group-003293-c7db378656bd_research.md`

## `sources/bpf-next/drivers/soc/rockchip/dtpm.c`
Purpose: Declares a static Dynamic Thermal Power Management hierarchy for RK3399.

Important symbols/configuration: `rk3399_hierarchy[]` is an `__initdata` tree with a root virtual node, a `package` virtual node, six CPU DT nodes, and one GPU DT node. `rockchip_dtpm_match_table[]` matches only `rockchip,rk3399`. Init/exit call `dtpm_create_hierarchy()` and `dtpm_destroy_hierarchy()`.

Dependencies/integration: DTPM core and DT node paths such as `/cpus/cpu@100` and `/gpu@ff9a0000`. `MODULE_SOFTDEP("pre: panfrost cpufreq-dt")` hints expected providers.

Risks/study notes: DT paths are hard-coded strings, so any binding/path changes break the hierarchy. There is no runtime probing fallback.
