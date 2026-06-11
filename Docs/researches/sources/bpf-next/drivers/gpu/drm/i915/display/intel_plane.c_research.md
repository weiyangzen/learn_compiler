# Research: sources/bpf-next/drivers/gpu/drm/i915/display/intel_plane.c

Source group: `group-001665-2e90f9be8e12`
Grouped report: `Docs/researches/groups/group-001665-2e90f9be8e12_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/display/intel_plane.c`
- Purpose: core i915 display plane helper implementation for atomic state lifecycle, plane visibility/rate calculations, async flip eligibility, framebuffer prepare/cleanup, panic scanout access, and per-CRTC plane commit ordering.
- Important symbols/configuration: `intel_plane_alloc/free`, `intel_plane_duplicate_state`, `intel_plane_destroy_state`, `intel_plane_atomic_check`, `plane_atomic_check`, `intel_plane_atomic_check_with_state`, `intel_crtc_planes_update_{noarm,arm}`, `intel_plane_check_clipping`, `intel_plane_check_src_coordinates`. The file also owns key plane-state translations between `uapi` and `hw`, plus generation-specific logic via `DISPLAY_VER()`, platform flags, and plane ids.
- Dependencies: heavy on DRM atomic helpers (`__drm_atomic_helper_*`, damage helpers, framebuffer refs/fences), i915 display state objects (`intel_crtc_state`, `intel_plane_state`, `intel_atomic_state`), watermark/scaler helpers (`skl_update_scaler_plane`, `skl_plane_relative_data_rate`), PSR/panic helpers, fb pinning, and fence/reservation handling.
- Integration role: this is the main bridge from generic DRM plane operations into i915 hardware-facing plane programming. The check path builds `enabled/active/scaled/nv12/async_flip` bitmasks and rate arrays in `intel_crtc_state`; the commit path splits non-arming vs arming writes and preserves SKL+ DDB ordering constraints.
- Risks: very branchy generation/platform behavior; joiner-secondary planes reuse primary UAPI state; NV12 UV/Y linking mutates plane participation dynamically; `prepare_fb` relies on fence chaining around modesets; visibility, watermark, and async-flip state interact in subtle ways; panic scanout only supports selected tilings/modifiers.
- Study notes: follow the path `intel_plane_atomic_check()` -> `plane_atomic_check()` -> `intel_plane_atomic_check_with_state()` -> `intel_plane_atomic_calc_changes()`. For runtime programming, compare `intel_crtc_planes_update_noarm()` with `intel_crtc_planes_update_arm()`. NV12 handling is centered in `icl_check_nv12_planes()`/`link_nv12_planes()`.
