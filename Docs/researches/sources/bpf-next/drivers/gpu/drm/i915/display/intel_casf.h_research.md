# Research: sources/bpf-next/drivers/gpu/drm/i915/display/intel_casf.h

Source group: `group-001648-331e94aa6205`
Grouped report: `Docs/researches/groups/group-001648-331e94aa6205_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/display/intel_casf.h`
- Purpose: declares the CASF configuration, state-readout, and programming API.
- Important symbols: `intel_casf_compute_config()`, `intel_casf_enable()`, `intel_casf_disable()`, `intel_casf_update_strength()`, `intel_casf_sharpness_get_config()`, `intel_casf_needs_scaler()`, and `intel_casf_scaler_compute_config()`.
- Integration role: lets the CRTC/scaler pipeline decide whether CASF consumes scaler resources and when hardware state must be programmed or read back.
- Study notes: the header shows CASF is driven entirely through `intel_crtc_state`; no separate global object exists here.
