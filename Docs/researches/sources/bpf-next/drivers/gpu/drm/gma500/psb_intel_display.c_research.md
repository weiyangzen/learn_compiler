# Research: sources/bpf-next/drivers/gpu/drm/gma500/psb_intel_display.c

Source group: `group-001642-fedce81a4984`
Grouped report: `Docs/researches/groups/group-001642-fedce81a4984_research.md`

## `sources/bpf-next/drivers/gpu/drm/gma500/psb_intel_display.c`
- Purpose: generic Intel-style display CRTC support for Poulsbo-class hardware: PLL limits, mode programming, current-mode reconstruction, cursor init, and helper table exports.
- Key symbols/config: `psb_intel_limits[]` plus `psb_intel_clock()` and `psb_intel_limit()` drive PLL search; `psb_intel_crtc_mode_set()` programs DPLL/pipe/plane and special-cases LVDS/SDVO/TV; `psb_intel_crtc_clock_get()` and `psb_intel_crtc_mode_get()` reconstruct current mode from registers; `psb_intel_crtc_init()` allocates `gma_crtc` and sets helper hooks.
- Dependencies/integration/risks: depends on `gma_display` helpers, chip-provided `clock_funcs`, and register maps from `psb_drv.h`; exported as `psb_intel_helper_funcs` and `psb_clock_funcs`. Risk/study note: powered-off mode reconstruction falls back to saved register snapshots, so save/restore correctness directly affects user-visible mode probing.
