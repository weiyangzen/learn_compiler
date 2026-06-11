# Research: sources/bpf-next/drivers/gpu/drm/tidss/tidss_scale_coefs.c

Source group: `group-001814-7f134f8ca6a4`
Grouped report: `Docs/researches/groups/group-001814-7f134f8ca6a4_research.md`

## `sources/bpf-next/drivers/gpu/drm/tidss/tidss_scale_coefs.c`
- Purpose: static scaler FIR coefficient repository plus selector logic.
- Important symbols/config: numerous precomputed `coef3_*` and `coef5_*` tables keyed by approximate scale ratio buckets; `tidss_get_scale_coefs()` converts DISPC `firinc` to an `inc` bucket and returns 3-tap or 5-tap tables.
- Dependencies/integration: consumed by `dispc_vid_calc_scaling()`/`dispc_vid_set_scaling()` in the DISPC backend.
- Risks/study notes: table choice for strong upscaling is explicitly non-linear (`M11/M16/M19` substituted for small `inc` to reduce artifacts); missing buckets log an error and return `NULL`, so caller robustness matters.
