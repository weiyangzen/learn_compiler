# Research: sources/bpf-next/drivers/gpu/drm/i915/display/intel_dbuf_bw.c

Source group: `group-001650-ec8ba5b75df9`
Grouped report: `Docs/researches/groups/group-001650-ec8ba5b75df9_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/display/intel_dbuf_bw.c`
- Purpose: tracks per-pipe DBUF bandwidth usage as a global atomic state object and derives the minimum CDCLK requirement implied by plane bandwidth distribution.
- Important symbols: internal state structs `intel_dbuf_bw` and `intel_dbuf_bw_state`, state accessors `intel_atomic_get_*_dbuf_bw_state()`, bandwidth builders `skl_plane_calc_dbuf_bw()` / `skl_crtc_calc_dbuf_bw()`, decision helpers `intel_dbuf_bw_changed()` / `intel_dbuf_bw_state_changed()`, policy functions `intel_dbuf_bw_min_cdclk()` and `intel_dbuf_bw_calc_min_cdclk()`, plus init/update hooks.
- Configuration/details: only active on `DISPLAY_VER >= 9`; cursors are explicitly ignored in bandwidth accounting; pre-gen11 platforms also account `plane_ddb_y[]`.
- Dependencies: DRM printing, display core/types, Skylake watermark/DDB helpers, and the global atomic object framework (`intel_global_state`, `intel_atomic_global_obj_init`, `intel_atomic_lock_global_state`).
- Integration role: this is a shared resource model feeding CDCLK decisions during atomic commits. It converts per-plane data rates and DDB slice placement into a conservative “maximum DBUF bandwidth” estimate and asks CDCLK code to react when the estimate changes.
- Risks: the model is intentionally conservative and assumes equal arbiter share per plane; if that assumption is too loose or too strict, CDCLK decisions may be suboptimal. Non-atomic disable path manually zeroes state, so callers must keep that in sync with actual modeset flows.
- Study notes: the key conceptual link is `plane_ddb` slice occupancy plus `data_rate[plane_id]` leading to a per-slice max, then multiplied by active-plane count to derive a total bandwidth ceiling.
