# Research: sources/bpf-next/drivers/video/fbdev/via/global.c

Source group: `group-003504-be84511ceb70`
Grouped report: `Docs/researches/groups/group-003504-be84511ceb70_research.md`

## `sources/bpf-next/drivers/video/fbdev/via/global.c`
- Purpose: Defines the VIA driver’s global mutable state defaults.
- Important symbols/configuration: Global flags for display topology and device state (`viafb_platform_epia_dvi`, `viafb_display_hardware_layout`, `viafb_DeviceStatus`, `viafb_refresh*`, `viafb_CRT_ON`, `viafb_DVI_ON`, `viafb_LCD_ON`, `viafb_SAMM_ON`, hotplug geometry, primary device) plus singleton pointers (`viafbinfo`, `viafbinfo1`, `viaparinfo`, `viaparinfo1`).
- Dependencies: Referenced across the VIA driver through `extern` declarations in `global.h`.
- Integration role: This is the central global state store that lets separate VIA compilation units coordinate display routing, refresh/mode defaults, and the “current” framebuffer instances.
- Risks: Singleton design means poor isolation for multiple devices, dual-fb complexity, and no visible synchronization for concurrent access.
- Study notes: Many later functions implicitly operate on these globals rather than explicit parameters, so keep this file open while reading the VIA code.
