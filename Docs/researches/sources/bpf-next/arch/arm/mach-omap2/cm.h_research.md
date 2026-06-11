# Research: sources/bpf-next/arch/arm/mach-omap2/cm.h

Source group: `group-000702-bd5e370f3ccb`
Grouped report: `Docs/researches/groups/group-000702-bd5e370f3ccb_research.md`

## `sources/bpf-next/arch/arm/mach-omap2/cm.h`
Common CM interface contract: defines timeouts, the per-SoC `struct cm_ll_data` callback table, global CM base descriptors, and the exported wrappers (`omap_cm_wait_module_ready`, `omap_cm_module_enable`, `omap_cm_xlate_clkctrl`, etc.). It bridges SoC-specific CM backends and higher layers that want uniform module-control semantics. Study note: the split between register-address translation and module state polling is deliberate, letting common code hide major PRCM layout differences.
