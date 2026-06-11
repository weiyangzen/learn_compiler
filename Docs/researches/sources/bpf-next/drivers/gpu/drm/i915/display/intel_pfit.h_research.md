# Research: sources/bpf-next/drivers/gpu/drm/i915/display/intel_pfit.h

Source group: `group-001664-929da7cfa910`
Grouped report: `Docs/researches/groups/group-001664-929da7cfa910_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/display/intel_pfit.h`
- Purpose: public pfit API and mode-valid hook.
- Important symbols: compute, enable/disable/get_config for ILK and i9xx, `intel_pfit_mode_valid()`.
- Dependencies/integration: consumed by mode-setup and readout code.
- Risks/study notes: concise map of fitter entrypoints by hardware family.
