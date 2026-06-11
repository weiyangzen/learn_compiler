# Research: sources/bpf-next/drivers/gpu/drm/i915/display/intel_crtc_state_dump.c

Source group: `group-001650-ec8ba5b75df9`
Grouped report: `Docs/researches/groups/group-001650-ec8ba5b75df9_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/display/intel_crtc_state_dump.c`
- Purpose: debug-only pretty-printer for `intel_crtc_state`, dumping mode timing, link parameters, output formats, infoframes, VRR/PSR/DSC state, CSC/LUT state, and per-plane state.
- Important symbols: `intel_crtc_state_dump()` is the main entry point; helpers include `intel_dump_crtc_timings()`, `intel_dump_m_n_config()`, `intel_dump_infoframe()`, `intel_dump_plane_state()`, `ilk_dump_csc()`, `vlv_dump_csc()`, and `intel_output_format_name()`.
- Configuration/details: output is gated by `drm_debug_enabled(DRM_UT_KMS)` and uses `drm_dbg_printer()`. `snprintf_output_types()` decodes the `output_types` bitmask using `output_type_str[]`; `output_format_str[]` maps `enum intel_output_format`.
- Dependencies: DRM mode/ELD/infoframe logging, i915 display state types, HDMI infoframe enable helpers, VRR helpers (`intel_vrr_*`), DSC dump (`intel_vdsc_state_dump()`), DPLL dump, and atomic plane iteration via `for_each_new_intel_plane_in_state`.
- Integration role: this is observability glue for the display pipeline; it does not change hardware state but is a dense reference for how `intel_crtc_state` fields relate to link training, transcoder selection, pfit, color pipeline, and plane visibility.
- Risks: it only dumps planes when a non-NULL atomic `state` is supplied; unknown `output_types` bits trigger `WARN_ON_ONCE`; gamut metadata currently logs `infoframes.drm`, so consumers should check whether that reuse is intentional.
- Study notes: this file is a good index of what i915 considers part of “complete CRTC state”; use it to discover field names and subsystem boundaries before tracing actual programming code.
