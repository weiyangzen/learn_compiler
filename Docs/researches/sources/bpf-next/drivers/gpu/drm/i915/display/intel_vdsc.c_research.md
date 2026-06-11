# Research: sources/bpf-next/drivers/gpu/drm/i915/display/intel_vdsc.c

Source group: `group-001669-cf7734d3cdb2`
Grouped report: `Docs/researches/groups/group-001669-cf7734d3cdb2_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/display/intel_vdsc.c`
- Purpose: implements Intel source-side DSC/VDSC policy, parameter computation, PPS programming, hardware enable/disable, state readout, and CDCLK impact estimation.
- Important symbols/configuration: `intel_dsc_source_support()`, `intel_dsc_get_slice_config()`, `intel_dsc_compute_params()`, `calculate_rc_params()`, `intel_dsc_pps_configure()`, `intel_dsc_enable()/disable()`, `intel_dsc_get_config()`, `intel_vdsc_min_cdclk()`. Slice topology is represented by `intel_dsc_slice_config`; PPS fields are stored in `drm_dsc_config`.
- Dependencies: uses DRM DSC helpers (`drm_dsc_*`, `drm_dsc_pps_payload_pack()`), fixed-point helpers, Intel display power/reference APIs, joiner helpers, register I/O via `intel_de_*`, QP lookup tables, and register definitions from `intel_vdsc_regs.h`.
- Integration role: sits between mode validation/CRTC state assembly and hardware programming. It also bridges transport-specific PPS delivery for DSI (`mipi_dsi_picture_parameter_set()`) and DP (`write_infoframe(... DP_SDP_PPS ...)`).
- Risks: many paths are platform-conditional (`DISPLAY_VER`, `HAS_DSC_*`, Rocket Lake, native 4:2:0 only on v14+). The DSI DSC 1.1 special case intentionally avoids interpolated RC params because panel VBT tables may be hardcoded; getting this wrong can create visible corruption.
- Study notes: follow the lifecycle: slice config selection -> `intel_dsc_compute_params()` -> register packing in `intel_dsc_pps_configure()` -> `intel_dsc_enable()` -> readback via `intel_dsc_get_config()`. The read/write symmetry is useful for debugging.
