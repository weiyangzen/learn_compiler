# Research: sources/bpf-next/arch/arm/mach-omap1/pm_bus.c

Source group: `group-000701-19a8d9004ff7`
Grouped report: `Docs/researches/groups/group-000701-19a8d9004ff7_research.md`

## `sources/bpf-next/arch/arm/mach-omap1/pm_bus.c`
Purpose: wires platform devices on OMAP1 into a default runtime-PM domain using `pm_clk`. Important symbols: `default_pm_domain`, `platform_bus_notifier`, `omap1_pm_runtime_init()`. Dependencies/integration: attaches to `platform_bus_type`, expects device clocks named `"ick"`/`"fck"`. Risks/study notes: minimal glue, but the clock-name convention is part of the integration contract.
