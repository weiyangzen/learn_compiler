# Research: sources/bpf-next/drivers/gpu/drm/i915/display/intel_vrr.h

Source group: `group-001669-cf7734d3cdb2`
Grouped report: `Docs/researches/groups/group-001669-cf7734d3cdb2_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/display/intel_vrr.h`
- Purpose: exported VRR API for atomic check/commit and debug/state paths.
- Important symbols/configuration: declarations cover capability checks, config/guardband computation, transcoder programming, enable/disable, push signaling, state readout, fixed-RR handling, and DC-balance window queries.
- Dependencies: forward-declares atomic state, connector, crtc, dsb, and display types.
- Integration role: provides the control surface other display units use to prepare VRR state and synchronize flips.
- Risks: the header exposes many state-inspection helpers, so stale assumptions about when `crtc_state->vrr` is populated versus read from hardware can matter to callers.
- Study notes: the API groups cleanly into check-time (`compute_*`), commit-time (`*_enable`, `*_disable`, `send_push`), and debug/readback (`get_config`, safe-window helpers).
