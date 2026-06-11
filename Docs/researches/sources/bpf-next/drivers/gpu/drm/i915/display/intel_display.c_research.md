# Research: sources/bpf-next/drivers/gpu/drm/i915/display/intel_display.c

Source group: `group-001652-06aeae2bc3f9`
Grouped report: `Docs/researches/groups/group-001652-06aeae2bc3f9_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/display/intel_display.c`

This is the central i915 display modeset/orchestration file. It glues DRM atomic state handling to Intel display hardware programming across many platform generations, covering pipe/transcoder setup, encoder sequencing, plane update flow, joiner/topology handling, fastset vs full modeset decisions, power-domain acquisition, and initial output discovery.

- Purpose:
  Implements the high-level display pipeline lifecycle:
  `atomic_check -> config computation -> modeset/fastset decision -> commit tail -> hardware enable/disable/update`.
  It also provides platform dispatch (`intel_init_display_hooks()`), mode validation (`intel_mode_valid()`), output probing (`intel_setup_outputs()`), and hardware readout helpers (`intel_crtc_get_pipe_config()`, `intel_encoder_current_mode()`).

- Important symbols and configuration:
  `intel_atomic_check()` is the main validator. It runs DRM helper checks, async-flip checks, joiner handling, link-bandwidth retries, plane/CDCLK/BW/PM demand/FBC checks, and determines whether each CRTC needs modeset or fastset.
  `intel_atomic_commit()` / `intel_atomic_commit_tail()` perform the actual commit sequencing, including fence waits, DSB/flipq preparation, DC-off wakeref management, disable/enable ordering, watermark updates, verification, and deferred cleanup.
  `intel_modeset_pipe_config()` and `intel_crtc_compute_config()` compute pipe timings, bpp, clocks, joiner-adjusted geometry, context latency, FDI/DP M/N, and VRR guardband.
  `intel_pipe_config_compare()` is the fastset gatekeeper: it compares computed software state against current hardware state with many field-specific checks and fastset exceptions.
  Joiner helpers (`is_bigjoiner()`, `intel_crtc_is_ultrajoiner()`, `enabled_joiner_pipes()`, `intel_atomic_check_joiner()`) encode multi-pipe display topologies and copy/replicate primary state into secondary CRTCs.
  Transcoder/pipe programming is split by generation: `i9xx_set_pipeconf()`, `ilk_set_pipeconf()`, `hsw_set_transconf()`, `intel_set_transcoder_timings()`, `bdw_set_pipe_misc()`.
  Platform hook tables (`skl_display_funcs`, `ddi_display_funcs`, `pch_split_display_funcs`, `vlv_display_funcs`, `i9xx_display_funcs`) select generation-specific enable/disable/readout behavior.

- Dependencies visible in this file:
  Heavy coupling to DRM core and atomic helpers (`drm_atomic_*`, vblank, connectors, encoders, planes, infoframes).
  Heavy coupling to i915 display subsystems: DPLL, watermarks, PSR, VRR, FBC, DRRS, DSB/flipq, panel fitting, DSI/DP/HDMI/CRT/LVDS/SDVO bring-up, power domains, CDCLK, PM demand, bandwidth/link training, CASF, underrun handling, color/LUT/CSC programming, DP tunnel and MST.
  Register programming is abstracted through `intel_de_read/write/rmw`, so this file is the policy/sequence layer above raw MMIO definitions.

- Integration role:
  This file is effectively the display control-plane coordinator for i915. Lower layers compute or program individual blocks, but this code decides ordering and compatibility:
  when to take power domains, when to disable planes before pipes, when to wait for vblank, when to enable audio/PSR/VRR/CASF, and when a change can be handled as a fastset instead of a full modeset.
  It also reconciles user-visible DRM state with hardware-specific derived state via `intel_crtc_copy_uapi_to_hw_state_*()`, readout helpers, and fastset comparison logic.

- Risks and tricky areas:
  The code is full of platform/version-specific workarounds (`skl_wa_827`, `icl_wa_scalerclkgating`, cursor/scaler gating WAs, async flip VTD WA, ADL/DG2 chicken bits). Small sequencing changes can regress specific generations.
  Joiner/ultrajoiner state is fragile: primary/secondary pipe masks, copied state, and enable-bit semantics are nonuniform and validated with WARNs rather than simplified invariants.
  Fastset safety depends on accurate `intel_pipe_config_compare()` coverage. Missing a field can produce silent hardware/software divergence.
  Commit ordering is delicate around PSR/VRR/DSB/flipq/DC states. `intel_atomic_commit_tail()` explicitly documents corruption risks if DC states are allowed during mixed arm/noarm register programming.
  Async flip support is intentionally narrow: only address-like plane updates are allowed, with many explicit rejection conditions.
  Output probing and hardware readout contain legacy/strap/VBT heuristics; comments note several unreliable BIOS/strap cases.

- Study notes:
  Best entry points are `intel_atomic_check()`, `intel_atomic_commit_tail()`, `intel_modeset_pipe_config()`, and `intel_pipe_config_compare()`.
  Track platform forks early: pre-gen5/i9xx, ILK/PCH-split, HSW/BDW, SKL+, DG2/XE_LPD. Many helpers are reused but behavior changes behind `DISPLAY_VER()` and platform flags.
  Joiner handling is a major theme in modern paths; trace `joiner_pipes`, `intel_primary_crtc()`, and `copy_joiner_crtc_state_modeset()` together.
  For timing/state derivation, pair `intel_set_transcoder_timings()` with `intel_get_transcoder_timings()` and `intel_crtc_readout_derived_state()`.
  For bring-up/probing, `intel_setup_outputs()` shows the legacy-to-modern port detection matrix and how encoder objects get populated.
