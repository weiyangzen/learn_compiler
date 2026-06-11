# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/sspl/dc_spl_isharp_filters.h

Source group: `group-001446-f2faa0a76c90`
Grouped report: `Docs/researches/groups/group-001446-f2faa0a76c90_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/sspl/dc_spl_isharp_filters.h`
- Purpose: public declarations for iSharp/blur-scale filter helpers and setup enums.
- Important symbols: `NUM_SHARPNESS_ADJ_LEVELS`, `struct scale_ratio_to_sharpness_level_adj`, `struct isharp_1D_lut_pregen`, `enum system_setup` (`SDR_NL`, `SDR_L`, `HDR_NL`, `HDR_L`), and APIs for building/querying 1D LUTs and blur-scale coefficient tables.
- Dependencies: `dc_spl_types.h`.
- Integration role: exposes the coefficient/LUT helper layer to the main SPL engine.
- Risks: `enum system_setup` is part of the cache indexing contract in the `.c`; adding modes requires coordinated table changes.
- Study notes: this header makes the split between “filter assets” and “scaler orchestration” explicit.
