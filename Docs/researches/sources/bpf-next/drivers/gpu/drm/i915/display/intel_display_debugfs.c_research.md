# Research: sources/bpf-next/drivers/gpu/drm/i915/display/intel_display_debugfs.c

Source group: `group-001653-4f6df4e31c63`
Grouped report: `Docs/researches/groups/group-001653-4f6df4e31c63_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/display/intel_display_debugfs.c`
- Purpose: debugfs exposure for display capabilities, runtime state, connector/CRTC/plane dumps, power domains, DDBs, MST topology, underrun reset, DSC/FEC controls, LPSP capability, and per-CRTC debug files.
- Important symbols/configuration: `intel_display_debugfs_list[]`; helpers such as `intel_crtc_info()`, `intel_connector_info()`, `intel_plane_uapi_info()`, `intel_plane_hw_info()`; optional `CONFIG_DRM_I915_DEBUG_VBLANK_EVADE` support for update histograms; writable debugfs fops for FIFO underrun reset and DSC/joiner forcing.
- Dependencies: heavy DRM/debugfs usage plus many display subsystems (`intel_dp`, `intel_psr`, `intel_hdcp`, `intel_tc`, `intel_wm`, `intel_fbc`, `intel_drrs`, `intel_vdsc`, etc.).
- Integration role: operator/developer introspection layer. It assembles live state from many modules under DRM object debugfs trees and root-level device debugfs.
- Risks: writable debugfs knobs mutate live policy (`force_dsc_en`, `force_dsc_bpc`, `force_joined_pipes`) and are lightly validated; lock coverage varies by path; many code paths assume connected encoders/CRTCs and return `-ENODEV` if state changes underneath.
- Study notes: useful map of what the driver considers important runtime state. The formatting helpers also reveal which `intel_*_state` fields matter during bring-up/debugging.
