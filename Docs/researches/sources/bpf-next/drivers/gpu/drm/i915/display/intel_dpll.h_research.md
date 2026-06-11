# Research: sources/bpf-next/drivers/gpu/drm/i915/display/intel_dpll.h

Source group: `group-001659-8e3485372030`
Grouped report: `Docs/researches/groups/group-001659-8e3485372030_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/display/intel_dpll.h`
- Purpose: declarations for the DPLL calculation/control helpers implemented in `intel_dpll.c`.
- Important symbols/configuration: exports legacy compute/get hooks, per-gen enable/disable functions, force-on/off helpers for VLV/CHV, and the reusable math helpers `i9xx_calc_dpll_params()`, `chv_calc_dpll_params()`, and `bxt_find_best_dpll()`.
- Dependencies: forward declarations only; actual struct layouts come from other display headers.
- Integration role: this is the narrow interface used by other display code and by `intel_dpll_mgr.c` to reuse platform math without exposing internal tables or search routines.
- Risks: naming overlaps the shared DPLL manager API (`intel_dpll_*`) and the legacy pipe-PLL helpers, so call sites need care to avoid mixing “shared DPLL reservation” with “legacy pipe PLL programming.”
- Study notes: this header is mostly about control-plane entry points; the data-plane hardware state types are intentionally defined elsewhere.
