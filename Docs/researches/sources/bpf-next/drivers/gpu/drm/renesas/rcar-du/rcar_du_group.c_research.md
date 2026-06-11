# Research: sources/bpf-next/drivers/gpu/drm/renesas/rcar-du/rcar_du_group.c

Source group: `group-001799-528ca70de204`
Grouped report: `Docs/researches/groups/group-001799-528ca70de204_research.md`

## `sources/bpf-next/drivers/gpu/drm/renesas/rcar-du/rcar_du_group.c`
- Purpose: manages DU “group” resources shared by pairs of CRTCs: global/semi-global register setup, pin/routing configuration, clock-input routing, group start/stop/restart, and DPAD/VSP routing updates.
- Important symbols/configuration: `rcar_du_group_setup()` writes the family of `DEFR*`, `DORCR`, `DPTSR`, `DIDSR` registers; `rcar_du_group_start_stop()` restarts groups when necessary; `rcar_du_group_set_routing()` configures DPAD1 source and fixed output levels for inactive DPAD paths.
- Dependencies/integration: called by CRTC get/put/start/plane-update paths; depends on per-SoC feature bits/masks and on CRTC helper `rcar_du_crtc_dsysr_clr_set()`.
- Risks: many configuration bits only latch under display reset (`DRES`), forcing disruptive restarts; special-case handling for missing DU2 on some SoCs and Gen2/Gen3 differences makes this code topology-sensitive.
- Study notes: this file explains why plane reassignment and output routing can trigger flicker: hardware updates are group-scoped, not purely per-CRTC.
