# Research: sources/bpf-next/drivers/gpu/drm/i915/display/intel_vdsc.h

Source group: `group-001669-cf7734d3cdb2`
Grouped report: `Docs/researches/groups/group-001669-cf7734d3cdb2_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/display/intel_vdsc.h`
- Purpose: public interface for the VDSC/DSC implementation used elsewhere in the i915 display stack.
- Important symbols/configuration: declares compute/program/readback helpers, power-domain selection, PPS emission for DSI/DP, SU/ET programming, state dump, bubble-adjusted pixel-rate calculation, and CDCLK/prefill helpers.
- Dependencies: forward-declares core display types (`intel_crtc_state`, `intel_display`, `intel_encoder`, `intel_dsb`, `intel_dsc_slice_config`) to avoid pulling heavy headers.
- Integration role: this is the contract consumed by atomic check/commit, encoder code, and prefill/watermark logic.
- Risks: one declaration stands out: `intel_dsc_get_bigjoiner_secondary()` is declared here but not implemented in the visible subset, so callers live elsewhere.
- Study notes: use this header as the API map for `intel_vdsc.c`; the function names group naturally into capability, config computation, hardware programming, state readout, and bandwidth/prefill support.
