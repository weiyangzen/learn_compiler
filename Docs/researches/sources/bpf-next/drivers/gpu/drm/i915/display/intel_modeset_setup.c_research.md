# Research: sources/bpf-next/drivers/gpu/drm/i915/display/intel_modeset_setup.c

Source group: `group-001664-929da7cfa910`
Grouped report: `Docs/researches/groups/group-001664-929da7cfa910_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/display/intel_modeset_setup.c`
- Purpose: boot/resume hardware state readout and sanitization for i915 display. `intel_modeset_setup_hw_state()` acquires `POWER_DOMAIN_INIT`, reads live CRTC/plane/encoder/connector state, repairs inconsistent BIOS/resume leftovers, then normalizes power/watermark/DPLL state.
- Important symbols: `intel_modeset_readout_hw_state()`, `intel_sanitize_all_crtcs()`, `intel_sanitize_encoder()`, `intel_crtc_disable_noatomic_*()`, `intel_crtc_copy_hw_to_uapi_state()`, plus joiner/portsync helpers (`get_transcoder_pipes()`, `get_portsync_pipes()`).
- Dependencies: DRM atomic state helpers, vblank/power-domain helpers, DPLL/watermark/CDCLK/BW/DBUF/FBC/PMDemand subsystems, PCH/display WA code, OpRegion notification, Type-C link-reset checks, encoder/connector `get_hw_state()` and `sync_state()` hooks.
- Integration role: bridges raw register readout into coherent software state so later atomic commits can treat inherited display state as valid. It also updates connector masks, LUT/CTM blobs, per-plane rates, min CDCLK, PMDemand clocks, and vblank/DMC state before normal runtime operation.
- Risks: heavy dependence on hook correctness; `FIXME` notes show partial plane readout and `NULL` atomic state passed into some encoder disable hooks; sanitization ordering is subtle for joiner/port-sync and Type-C HPD timing; bogus BIOS/DPLL handling intentionally clamps to “off,” which avoids worse corruption but can blank outputs.
- Study notes: read this as a state machine in phases: early WAs/VGA off, readout, connector atomic sync, per-encoder cleanup, per-CRTC forced shutdown, then watermark/power cleanup. The noatomic disable path is a key recovery path distinct from normal atomic modesets.
