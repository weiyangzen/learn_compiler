# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/sspl/dc_spl_isharp_filters.c

Source group: `group-001446-f2faa0a76c90`
Grouped report: `Docs/researches/groups/group-001446-f2faa0a76c90_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/sspl/dc_spl_isharp_filters.c`
- Purpose: stores generated iSharp and blur/scale coefficient tables and provides logic to derive sharpness-adjusted LUTs and bind blur-scale filters into DSCL programming data.
- Important symbols: static tables such as `filter_isharp_1D_lut_3p0x`, `filter_isharp_bs_*`, converted `_s1_12` variants, mutable cache `filter_isharp_1D_lut_pregen`, sharpness mapping tables `sharpness_level_adj`, and APIs `spl_build_isharp_1dlut_from_reference_curve`, `spl_get_pregen_filter_isharp_1D_lut`, `spl_dscl_get_blur_scale_coeffs_64p`, `spl_set_blur_scale_data`.
- Dependencies: SPL fixed-point math, `dc_spl_filters.h`, debug helpers, and `dscl_prog_data`.
- Integration role: supplies the coefficient assets and per-setup sharpness LUTs that `dc_spl.c` injects into the final scaler programming structure.
- Risks: large embedded tables are effectively binary assets with little local validation; pre-generated LUT cache is global mutable state with no visible locking; invalid tap counts only trigger a debug break and `NULL`.
- Study notes: there are both S1.10 and S1.12 blur/scale tables; sharpness level is derived from user level plus optional scale-ratio attenuation before the 1D LUT cache is regenerated.
