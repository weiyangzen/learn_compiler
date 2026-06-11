# Research: sources/bpf-next/drivers/gpu/drm/i915/display/intel_vrr.c

Source group: `group-001669-cf7734d3cdb2`
Grouped report: `Docs/researches/groups/group-001669-cf7734d3cdb2_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/display/intel_vrr.c`
- Purpose: implements Variable Refresh Rate timing computation, guardband calculation, transcoder programming, push handling, state readback, and newer DC-balance support.
- Important symbols/configuration: `intel_vrr_is_capable()`, `intel_vrr_compute_config()`, `intel_vrr_compute_guardband()`, `intel_vrr_set_transcoder_timings()`, `intel_vrr_enable()/disable()`, `intel_vrr_send_push()`, `intel_vrr_get_config()`, and the DC-balance helpers. CMRR scaffolding exists but is effectively disabled by `if (!HAS_CMRR(display) || true)`.
- Dependencies: uses connector/DP capability helpers, DMC hooks, PSR/ALPM guardband contributors, DSB writes, watermark/prefill logic (`skl_prefill*`, `skl_watermark_max_latency()`), and VRR register definitions from `intel_vrr_regs.h`.
- Integration role: bridges mode negotiation and runtime flip signaling. It computes `crtc_state->vrr.*`, programs transcoder registers, interacts with DP/eDP adaptive-sync transport timing, and coordinates with PSR/frame-change paths.
- Risks: behavior changes notably on “always use VRR timing generator” platforms (`DISPLAY_VER >= 30`), on pre-v13 latency-adjusted hardware, and when joiners are present. There are several TODO/FIXME notes around joiner sequencing, HDMI optimized guardbands, and CMRR semantics.
- Study notes: follow three layers separately: capability gating, timing/guardband computation, and runtime control (`TRANS_PUSH`, enable/disable, readback). The conversion helpers between guardband and pipeline-full are key for pre-v13 hardware.
