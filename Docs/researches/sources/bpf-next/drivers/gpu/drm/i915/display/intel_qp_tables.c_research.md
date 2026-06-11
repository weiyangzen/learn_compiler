# Research: sources/bpf-next/drivers/gpu/drm/i915/display/intel_qp_tables.c

Source group: `group-001666-11c7e6d62aa6`
Grouped report: `Docs/researches/groups/group-001666-11c7e6d62aa6_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/display/intel_qp_tables.c`
- Purpose: stores static DSC rate-control QP lookup tables and exposes helpers to fetch min/max QP by bits-per-component, buffer range, bits-per-pixel index, and 4:2:0 vs 4:4:4 mode.
- Important symbols/config: the `rc_range_*` arrays encode C-model-derived tables; `PARAM_TABLE` dispatches by `bpc`; `intel_lookup_range_min_qp()` and `intel_lookup_range_max_qp()` are the only exported logic.
- Dependencies and integration: depends on `drm_dsc.h` for `DSC_NUM_BUF_RANGES`; it is a data backend for DSC PPS/rate-control configuration elsewhere in i915.
- Risks and study notes: there is no bounds checking on `buf_i` or `bpp_i`; the caller must convert bpp to the correct 0.5-step index and honor the comment that YCbCr420 PPS bpp encoding differs from target bpp; unsupported `bpc` falls through `MISSING_CASE()` and returns `0`.
