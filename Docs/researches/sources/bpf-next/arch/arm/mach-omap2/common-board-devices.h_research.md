# Research: sources/bpf-next/arch/arm/mach-omap2/common-board-devices.h

Source group: `group-000702-bd5e370f3ccb`
Grouped report: `Docs/researches/groups/group-000702-bd5e370f3ccb_research.md`

## `sources/bpf-next/arch/arm/mach-omap2/common-board-devices.h`
Minimal board-level declaration header exposing `n8x0_legacy_init()` and `n8x0_menelaus_platform_data`. It sits outside the clockdomain/CM core and only provides linkage for legacy board-device setup. Study note: no local logic or configuration beyond the external symbols.
