# Research: sources/bpf-next/drivers/gpu/drm/renesas/rcar-du/rcar_du_crtc.c

Source group: `group-001799-528ca70de204`
Grouped report: `Docs/researches/groups/group-001799-528ca70de204_research.md`

## `sources/bpf-next/drivers/gpu/drm/renesas/rcar-du/rcar_du_crtc.c`
- Purpose: DRM CRTC implementation for DU channels, covering timing generation, clock selection/DPLL programming, CMM hookup, vblank/page-flip handling, atomic enable/disable/flush, and Gen3 CRC source support.
- Important symbols/configuration: `rcar_du_crtc_set_display_timing()` is the key hardware-programming path; `rcar_du_crtc_update_planes()` maps logical planes onto hardware priorities and group timing associations; `rcar_du_cmm_*` integrates gamma LUT validation/setup; `crtc_funcs_gen2/gen3` expose differing CRC capabilities.
- Dependencies/integration: depends on group management, plane state, VSP integration, LVDS/DSI clock helpers, CMM runtime API, and DRM atomic/vblank helpers. IRQ handler services per-CRTC status and page-flip completion.
- Risks: group restarts are used to apply routing/plane-association changes and may cause visible flicker; page-flip and vblank timeout paths manually complete events to avoid hangs; clock routing logic branches heavily on SoC feature masks and may be fragile for new variants.
- Study notes: read in three passes: timing/clock setup, atomic lifecycle, then IRQ/page-flip/CMM/CRC extras. The `rcrtc->initialized` guard explains why `.atomic_begin()` and `.atomic_enable()` can both call `rcar_du_crtc_get()` safely.
