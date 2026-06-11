# Research: sources/bpf-next/drivers/gpu/drm/i915/display/intel_pfit_regs.h

Source group: `group-001664-929da7cfa910`
Grouped report: `Docs/researches/groups/group-001664-929da7cfa910_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/display/intel_pfit_regs.h`
- Purpose: panel-fitter register definitions for GMCH and CPU fitters.
- Important symbols/config: `PFIT_CONTROL`, `PFIT_PGM_RATIOS`, `PFIT_AUTO_RATIOS`, `PF_CTL`, `PF_WIN_POS`, `PF_WIN_SZ`, `PF_VSCALE`, `PF_HSCALE`, and many bitfield macros for scaling/filter/pipe selection.
- Dependencies: register-definition macros from `intel_display_reg_defs.h`.
- Integration role: ABI header for all pfit programming/readout code.
- Risks/study notes: generated semantics depend on exact field macros; there appears to be a probable macro typo for `PF_FILTER_EDGE_*` using `PF_FILTER_EDGE_MASK`, which is not defined in the shown file.
