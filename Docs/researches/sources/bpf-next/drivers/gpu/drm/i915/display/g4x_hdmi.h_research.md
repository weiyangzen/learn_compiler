# Research: sources/bpf-next/drivers/gpu/drm/i915/display/g4x_hdmi.h

Source group: `group-001645-a16cea71a28b`
Grouped report: `Docs/researches/groups/group-001645-a16cea71a28b_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/display/g4x_hdmi.h`
- Purpose: public declarations for the G4x-era HDMI module.
- Important symbols: `g4x_hdmi_init()` and `g4x_hdmi_connector_atomic_check()`.
- Dependencies: forward declarations and `i915_reg_t`, with `#ifdef I915` stubs matching the rest of the display headers.
- Integration role: narrow interface used by broader display initialization and atomic-check code.
- Risks: stubbed fallback behavior can hide mistakes if compiled outside normal i915 configuration.
- Study notes: the header reflects that almost all interesting HDMI logic is intentionally kept private to `g4x_hdmi.c`.
