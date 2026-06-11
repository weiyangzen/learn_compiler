# Research: sources/bpf-next/drivers/gpu/drm/i915/display/intel_color.h

Source group: `group-001649-54928522edd0`
Grouped report: `Docs/researches/groups/group-001649-54928522edd0_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/display/intel_color.h`
- Purpose: public interface for the display color subsystem used by CRTC and plane commit paths.
- Important symbols/configuration: exposes lifecycle (`intel_color_init()`, `intel_color_init_hooks()`, `intel_color_crtc_init()`), atomic/commit helpers (`intel_color_check()`, `intel_color_prepare_commit()`, `intel_color_commit_*()`), state readback/comparison (`intel_color_get_config()`, `intel_color_lut_equal()`), and plane pipeline entry points.
- Dependencies/integration: depends on forward declarations for display, CRTC, plane, DSB, and DRM blob types; included by CRTC/plane/display code rather than owning any policy itself.
- Risks/study notes: the header shows the color subsystem spans both pipe-level and plane-level programming, so callers need to understand whether they are interacting with CRTC color state, plane HDR state, or DSB staging.
