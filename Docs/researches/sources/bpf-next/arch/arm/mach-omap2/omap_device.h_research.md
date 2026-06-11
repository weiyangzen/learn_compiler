# Research: sources/bpf-next/arch/arm/mach-omap2/omap_device.h

Source group: `group-000703-4e8c2b48a664`
Grouped report: `Docs/researches/groups/group-000703-4e8c2b48a664_research.md`

## `sources/bpf-next/arch/arm/mach-omap2/omap_device.h`
- Purpose: public `omap_device` structure and API declarations.
- Important symbols: state constants, `OMAP_DEVICE_SUSPENDED`, `struct omap_device`, `omap_device_enable()/idle()`, hardreset APIs, `to_omap_device()`.
- Integration role: header contract between platform code, drivers, and hwmod integration.
- Study notes: structure explicitly tracks platform device, associated hwmods, driver bind status, and internal power state.
