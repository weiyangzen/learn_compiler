# Research: sources/bpf-next/drivers/gpu/drm/i915/display/intel_casf.c

Source group: `group-001648-331e94aa6205`
Grouped report: `Docs/researches/groups/group-001648-331e94aa6205_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/display/intel_casf.c`
- Purpose: implements CASF (Content Adaptive Sharpness Filter) support introduced for newer hardware. It programs a sharpening LUT, computes filter coefficients, reserves scaler resources, and enables/disables the hardware block.
- Important symbols/configuration: `sharpness_lut[]` is a one-time programmed default lookup table; `filtercoeff_1/2/3` are 7-tap presets selected by output resolution; `intel_casf_compute_config()` maps user `sharpness_strength` into hardware 4.4 fixed-point form and derives `win_size`.
- Core logic: `intel_casf_compute_win_size()` chooses 3x3/5x5/7x7 based on pixel count thresholds. `intel_casf_scaler_compute_config()` normalizes the chosen filter coefficients and converts them into scaler coefficient format. `intel_casf_enable()` loads LUT/coefs, writes `SHARPNESS_CTL`, and calls `skl_scaler_setup_casf()`. `intel_casf_update_strength()` updates runtime strength and rewrites scaler window size to trigger hardware consumption.
- Dependencies/integration: tightly coupled to pipe scaler 1 (`SKL_PS_*`, `GLK_PS_COEF_*`) and explicitly assumes the second scaler is used for CASF. Uses `intel_de_{read,write,rmw}`, `intel_crtc_state`, and scaler data types from `skl_scaler.h`.
- Risks: CASF is mutually exclusive with pipe scaling and unsupported with joiner pipes. `intel_casf_write_coeff()` warns if scaler id is not `1`, so routing/resource allocation must be correct elsewhere. Coefficient generation uses integer normalization, so precision loss is deliberate.
- Study notes: `intel_casf_compute_config()` is the main policy entry point; `intel_casf_scaler_compute_config()` and `intel_casf_write_coeff()` explain how CASF reuses scaler hardware.
