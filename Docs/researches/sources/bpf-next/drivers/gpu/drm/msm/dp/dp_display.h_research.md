# Research: sources/bpf-next/drivers/gpu/drm/msm/dp/dp_display.h

Source group: `group-001718-79ed29217c9c`
Grouped report: `Docs/researches/groups/group-001718-79ed29217c9c_research.md`

## `sources/bpf-next/drivers/gpu/drm/msm/dp/dp_display.h`
- Purpose: public DP display interface shared with the rest of the MSM DRM stack.
- Important symbols/configuration: `struct msm_dp` exposes only high-level DRM-facing state such as `connector`, `next_bridge`, `link_ready`, `power_on`, `is_edp`, audio handle, and `psr_supported`; `DP_MAX_PIXEL_CLK_KHZ` is the shared pixel-clock limit used in mode validation.
- Dependencies/integration: includes `dp_panel.h` and snapshot support; function declarations cover mode enumeration, video-test queries, audio completion signaling, PSR control, and debugfs setup.
- Risks: `struct msm_dp` is intentionally smaller than the private implementation, so callers must not assume it owns link/panel/ctrl internals; those remain in `msm_dp_display_private`.
- Study notes: use this header to understand what the bridge/connector layer is allowed to do without reaching into the display-private object.
