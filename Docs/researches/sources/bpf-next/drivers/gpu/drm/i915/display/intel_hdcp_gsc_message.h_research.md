# Research: sources/bpf-next/drivers/gpu/drm/i915/display/intel_hdcp_gsc_message.h

Source group: `group-001662-7da9d058e519`
Grouped report: `Docs/researches/groups/group-001662-7da9d058e519_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/display/intel_hdcp_gsc_message.h`
- Purpose: minimal declaration header for the GSC-backed HDCP2 initialization/teardown entry points.
- Important symbols/configuration: `intel_hdcp_gsc_init()` and `intel_hdcp_gsc_fini()`.
- Dependencies: only forward-declares `struct intel_display`; concrete behavior is in `intel_hdcp_gsc_message.c`.
- Integration role: lets `intel_hdcp.c` switch component setup between GSC and classic typed component binding.
- Risks and study notes: no ABI details are exposed here; callers must still gate usage with platform checks such as `USE_HDCP_GSC()`.
