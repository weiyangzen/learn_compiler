# Research: sources/bpf-next/arch/arm/mach-omap2/omap_device.c

Source group: `group-000703-4e8c2b48a664`
Grouped report: `Docs/researches/groups/group-000703-4e8c2b48a664_research.md`

## `sources/bpf-next/arch/arm/mach-omap2/omap_device.c`
- Purpose: `omap_device` wrapper integrating `omap_hwmod` power/clock behavior with Linux platform devices and PM domains.
- Important symbols: `omap_device_alloc()`, `omap_device_build_from_dt()`, `_add_clkdev()`, runtime/system PM-domain callbacks, `omap_device_enable()/idle()`, hardreset helpers, platform-bus notifier, late-idle pass.
- Dependencies: hwmod framework, clkdev/OF clock lookup, PM runtime, DT `ti,hwmods`, platform bus notifications.
- Integration role: legacy integration layer translating SoC hwmod metadata into device-level power management and clock aliases, especially for DT-created platform devices.
- Risks: mixed DT and legacy assumptions; skip path for DMA and modules handled by `ti-sysc`; `_driver_status`-based behavior can leave devices enabled until late init; failure cases attach a warning PM domain.
- Study notes: clock alias creation falls back from named clock lookup to `of_find_node_by_name(NULL, clk_name)`, which is loose and name-based rather than phandle-based.
