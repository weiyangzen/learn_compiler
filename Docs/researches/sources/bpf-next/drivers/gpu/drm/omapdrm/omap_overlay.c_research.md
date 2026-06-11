# Research: sources/bpf-next/drivers/gpu/drm/omapdrm/omap_overlay.c

Source group: `group-001758-0a0e0e997f43`
Grouped report: `Docs/researches/groups/group-001758-0a0e0e997f43_research.md`

## `sources/bpf-next/drivers/gpu/drm/omapdrm/omap_overlay.c`
- Purpose: manage assignment of scarce hardware overlays to DRM planes under atomic state.
- Important symbols: `overlay_id_to_name`, `omap_plane_find_free_overlay()`, `omap_overlay_assign()`, `omap_overlay_release()`, `omap_overlay_update_state()`, overlay init/destroy, `omap_hwoverlays_init()/destroy()`.
- Dependencies: DRM atomic global state (`omap_get_global_state()`), OMAP DISPC overlay capability/format queries, `omap_hw_overlay` type from the header.
- Integration role: this is the allocation layer between abstract DRM planes and physical DISPC overlays, including optional dual-overlay allocation for wide planes.
- Risks: assignment failure unwinds only current transaction state; persistent overlay state correctness depends on callers releasing old assignments during atomic check. `omap_overlay_update_state()` disables hardware when an overlay falls out of the global map.
- Study notes: the important data structure is `state->hwoverlay_to_plane`; overlay assignment is transactional and intended to be resolved during atomic check, not during commit.
