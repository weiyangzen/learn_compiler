# Research: sources/bpf-next/drivers/gpu/drm/i915/display/intel_dp_aux_backlight.c

Source group: `group-001658-66e15b8b3ed4`
Grouped report: `Docs/researches/groups/group-001658-66e15b8b3ed4_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/display/intel_dp_aux_backlight.c`
- Purpose: implements eDP backlight control over DP AUX for i915, supporting both Intel’s proprietary HDR/TCON path and the VESA eDP backlight interface, with runtime probing and fallback.
- Important symbols/config:
  - Intel proprietary DPCD addresses/macros like `INTEL_EDP_HDR_TCON_CAP*`, `INTEL_EDP_HDR_GETSET_CTRL_PARAMS`, `INTEL_EDP_BRIGHTNESS_NITS_*`.
  - `enum intel_dp_aux_backlight_modparam` gates probing via `display->params.enable_dpcd_backlight`.
  - Two callback tables: `intel_dp_hdr_bl_funcs` and `intel_dp_vesa_bl_funcs`.
  - Entry point: `intel_dp_aux_init_backlight_funcs()`.
- Dependencies:
  - DP AUX helpers: `drm_dp_dpcd_read*`, `drm_edp_backlight_*`.
  - i915 panel/backlight helpers: PWM setup/get/set/enable/disable, HDR mode detection, colorimetry helpers, EDID/HDR metadata stored in `connector->base.display_info`.
- Integration role:
  - Chooses one backlight backend and installs `panel->backlight.funcs`.
  - Mixes AUX and PWM depending on panel capability and current HDR/SDR mode.
  - Writes panel luminance override and content luminance metadata into DPCD when Intel HDR path is active.
- Risks:
  - Probe order matters: Intel path is intentionally tried before VESA because Intel OUI programming can break later VESA probing.
  - Proprietary Intel path is rejected unless HDR static metadata exists, except when forced by module param; this avoids ambiguous nits scaling but can leave otherwise-working hardware unused.
  - Several “assume full brightness” / fallback paths can mask partial sink misconfiguration.
- Study notes:
  - Good file for understanding how i915 bridges panel VBT hints, EDID metadata, DPCD capability bits, and legacy PWM into one backlight abstraction.
  - Compare `*_setup_backlight`, `*_enable_backlight`, and `*_set_backlight` pairs to see SDR/HDR mode switching semantics.
