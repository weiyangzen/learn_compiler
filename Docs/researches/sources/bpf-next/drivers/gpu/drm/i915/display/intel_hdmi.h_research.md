# Research: sources/bpf-next/drivers/gpu/drm/i915/display/intel_hdmi.h

Source group: `group-001662-7da9d058e519`
Grouped report: `Docs/researches/groups/group-001662-7da9d058e519_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/display/intel_hdmi.h`
- Purpose: public declarations for HDMI connector setup, mode computation, infoframe helpers, scrambling, BPC/TMDS/DSC helpers, and a few generation-specific infoframe functions.
- Important symbols/configuration: exports `intel_hdmi_init_connector()`, `intel_hdmi_compute_config()`, `intel_hdmi_compute_has_hdmi_sink()`, `intel_hdmi_handle_sink_scrambling()`, `intel_hdmi_tmds_clock()`, DSC sizing helpers, infoframe accessors, and `intel_hdmi_is_frl()`.
- Dependencies: forward-declares DRM and i915 display structures plus HDMI infoframe/output format enums.
- Integration role: consumed by other display modules that need HDMI capability checks, config derivation, or hardware state reads without pulling in the full implementation.
- Risks and study notes: header exposes utility functions with policy embedded in the `.c` file, especially around DSC, scrambling, and sink-format selection; understanding behavior still requires reading `intel_hdmi.c`.
