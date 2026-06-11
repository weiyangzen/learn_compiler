# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/dsc/rc_calc.c

Source group: `group-001420-d27adef62e20`
Grouped report: `Docs/researches/groups/group-001420-d27adef62e20_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/dsc/rc_calc.c`
Purpose: wrapper that computes DSC rate-control parameters using floating-point helpers when `CONFIG_DRM_AMD_DC_FP` is enabled. Key symbols: `calc_rc_params`, local mapping from DRM PPS flags to `colour_mode`/`bits_per_comp`, and `_do_calc_rc_params` under `DC_FP_START/END`. Dependencies/integration: depends on `dml/dsc/rc_calc_fpu.h`; used by `dsc_prepare_config` before final DRM helper computation. Risks/study notes: when FP support is disabled this function becomes a no-op, so downstream code must tolerate unchanged `rc_params`; there is also a typo `is_navite_422_or_420`, but it is local only.
