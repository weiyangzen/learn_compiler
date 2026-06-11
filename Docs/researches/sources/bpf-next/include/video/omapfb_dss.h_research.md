# Research: sources/bpf-next/include/video/omapfb_dss.h

Source group: `group-003889-eafdebc02d92`
Grouped report: `Docs/researches/groups/group-003889-eafdebc02d92_research.md`

## `sources/bpf-next/include/video/omapfb_dss.h`
Purpose: large public API/compatibility header for the OMAP DSS and FB stack. Important symbols include DISPC IRQ bits, the many enums for display/plane/channel/color/rotation/output/DSI modes, timing structs (`omap_video_timings`, DSI timing/config structs), runtime objects (`omap_overlay`, `omap_overlay_manager`, `omap_dss_device`, `omap_dss_driver`), transport-specific ops tables, and the CONFIG_FB_OMAP2 function surface with no-op/NULL stubs otherwise. Integration role is the contract between DSS core, outputs, panels, overlays, and users of the compat API; risks are mixed blocking/non-blocking callback rules, heavy config dependence via stubbed APIs, and bitmask enums that are easy to misuse. Study note: start from `omap_dss_device` and its `ops`, then overlay managers, then the transport-specific interfaces.
