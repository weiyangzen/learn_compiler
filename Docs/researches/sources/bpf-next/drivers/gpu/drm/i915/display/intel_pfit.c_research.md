# Research: sources/bpf-next/drivers/gpu/drm/i915/display/intel_pfit.c

Source group: `group-001664-929da7cfa910`
Grouped report: `Docs/researches/groups/group-001664-929da7cfa910_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/display/intel_pfit.c`
- Purpose: panel fitter configuration/validation for both PCH-era CPU fitters and older GMCH fitters, including scaling policy and hardware register programming/readout.
- Important symbols: `intel_pfit_compute_config()`, `pch_panel_fitting()`, `gmch_panel_fitting()`, `intel_pfit_mode_valid()`, `ilk_pfit_enable()/disable()/get_config()`, `i9xx_pfit_enable()/disable()/get_config()`.
- Dependencies: DRM rectangles/scaling helpers, connector scaling mode, display version/platform checks, LVDS/PFIT register definitions, scaler validation on newer hardware.
- Integration role: translates connector scaling policy into CRTC fitter state, validates geometry/timing restrictions, and programs or reads hardware-specific panel fitter registers during modesets/readout.
- Risks: many generation-specific limitations; pre-SKL checks manually enforce centering, no cloning, source-size maxima, and restricted downscale ratio; GMCH path mutates adjusted timings directly and does not support downscaling on several generations.
- Study notes: there are two separate models: GMCH pfit rewrites mode timings/borders, while PCH/CPU pfit keeps mode timings and defines a destination window. SKL+ largely delegates validity to scaler code.
