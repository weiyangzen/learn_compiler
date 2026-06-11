# Research: sources/bpf-next/arch/arm/mach-omap2/omap_hwmod.c

Source group: `group-000704-b6b8cd4d96cd`
Grouped report: `Docs/researches/groups/group-000704-b6b8cd4d96cd_research.md`

## `sources/bpf-next/arch/arm/mach-omap2/omap_hwmod.c`
- Purpose: core OMAP hwmod runtime and boot-time orchestration. It registers hwmods/OCP links, resolves clocks and DT resources, manages module state transitions (`REGISTERED` → `CLKS_INITED` → `INITIALIZED` → `ENABLED`/`IDLE`/`DISABLED`), and bridges legacy hwmod data with newer `ti-sysc` module descriptions.
- Important symbols: `soc_ops` abstracts SoC-specific PRCM/reset behavior; `omap_hwmod_list` and `clkctrl_providers` are the main global registries; `_enable/_idle/_shutdown/_reset` are the central lifecycle paths; `_update_sysc_cache`, `_enable_sysc`, `_idle_sysc`, `_shutdown_sysc` implement OCP `SYSCONFIG` programming; `_init_mpu_rt_base` and `omap_hwmod_parse_module_range` map register access from DT; `omap_hwmod_init_module()` is the dynamic `ti-sysc` entrypoint.
- Dependencies: Linux clock framework (`clk_get`, `clk_prepare`, `clk_enable`), OF/DT APIs, memblock during early boot, OMAP clockdomain/powerdomain/PRM/CM helpers, and reset helpers from platform-specific files such as `i2c.h`, `mmc.h`, `hdq1w.h`, `wd_timer.h`.
- Integration role: this is the convergence point between static SoC data files, DT `ti,hwmods` / `ti,clkctrl` descriptions, and runtime PM-style module control used indirectly by `omap_device` and drivers.
- Risks: much behavior depends on correct flags/class metadata; many operations only warn on mismatches or missing pieces and continue. Iteration helpers like `omap_hwmod_for_each()` do not actually take `list_lock`, so callers rely on boot-time/static usage. Reset/idle sequencing is hardware-sensitive and mixes cached `SYSCONFIG`, direct PRCM control, and optional clocks, making regressions easy if flags are wrong.
- Study notes: `omap_hwmod_init_module()` has two distinct paths: existing statically-described hwmods are checked for consistency, while dynamically-created ones are allocated via `omap_hwmod_allocate_module()`. OMAP4+ can switch from direct PRCM modulemode control to clock-framework-managed `clkctrl` via `_lookup_clkctrl_clk()` and `HWMOD_OMAP4_CLKFWK_CLKCTR_CLOCK`.
