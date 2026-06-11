# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/dce110/dce110_transform_v.c

Source group: `group-001393-af8aff7eac18`
Grouped report: `Docs/researches/groups/group-001393-af8aff7eac18_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/dce110/dce110_transform_v.c`
- Purpose: underlay transform/scaler implementation for DCE11, including viewport math, overscan, scaling ratios, filter programming, line-buffer setup, and pixel storage depth.
- Important symbols: `calculate_viewport`, `setup_scaling_configuration`, `program_multi_taps_filter`, `calculate_inits`, `dce110_xfmv_set_scaler`, `dce110_xfmv_set_pixel_storage_depth`, and `dce110_xfmv_funcs`.
- Dependencies: `dce110_transform_v.h`, DCE11 scaler/LB registers, shared filter helpers like `get_filter_4tap_64p`, fixed-point helpers like `dc_fixpt_u2d19`, CSC/regamma callbacks from sibling files.
- Integration role: central underlay transform object; its vtable ties together scaler programming plus CSC/regamma operations from the OPP helper files.
- Risks: initialization math is simplistic (`integer=1` and direct ratio conversion); only a few tap counts are supported; 4:2:0 handling is special-cased; unsupported pixel depth hits `BREAK_TO_DEBUGGER`.
- Study notes: coefficient RAM power-gating is explicitly managed during filter writes; filter programming is skipped if the chosen coefficient tables match cached pointers.
