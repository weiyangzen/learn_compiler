# Research: sources/bpf-next/arch/arm/mach-omap2/clockdomain.c

Source group: `group-000702-bd5e370f3ccb`
Grouped report: `Docs/researches/groups/group-000702-bd5e370f3ccb_research.md`

## `sources/bpf-next/arch/arm/mach-omap2/clockdomain.c`
Core OMAP clockdomain manager: owns the global `clkdm_list`, resolves name-based dependencies, registers SoC-specific `clkdm_ops`, and exposes the lifecycle used by clocks/hwmods (`clkdm_clk_enable/disable`, `clkdm_allow_idle/deny_idle`, dependency add/remove, context save/restore). It depends on powerdomain services (`pwrdm_lookup`, `pwrdm_lock`, `pwrdm_state_switch_nolock`), SoC detection, CPU PM notifier hooks, and arch callbacks in `arch_clkdm`. Risks: dependency usecounts are decremented without underflow guards in `_clkdm_del_*`, `clkdm_add_sleepdep()` / `clkdm_del_sleepdep()` look up `wkdep_srcs` instead of `sleepdep_srcs`, and AM43xx notifier-driven context save/restore only works if the registered ops actually implement those hooks.
