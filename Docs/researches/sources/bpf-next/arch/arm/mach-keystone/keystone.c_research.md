# Research: sources/bpf-next/arch/arm/mach-keystone/keystone.c

Source group: `group-000699-f1966e7fbbeb`
Grouped report: `Docs/researches/groups/group-000699-f1966e7fbbeb_research.md`

## `sources/bpf-next/arch/arm/mach-keystone/keystone.c`
- Device-tree machine support for Keystone2. It installs a platform PM domain with PM clock notifiers, applies DMA offseting for non-DT-created devices on LPAE/high-memory systems, and implements `pv_fixup` so kernels can run when DRAM sits in the high physical window.
- Important symbols: `keystone_pm_runtime_init()`, `keystone_platform_notifier`, `keystone_pv_fixup()`, and the `DT_MACHINE_START`. Risks/study notes: `pv_fixup` only accepts two physical windows and prints a critical error otherwise; DMA-offset hack only applies to devices lacking `of_node`.
