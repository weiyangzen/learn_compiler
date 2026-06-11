# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/sspl/dc_spl_filters.h

Source group: `group-001446-f2faa0a76c90`
Grouped report: `Docs/researches/groups/group-001446-f2faa0a76c90_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/sspl/dc_spl_filters.h`
- Purpose: header for SPL filter-conversion helpers.
- Important symbols: `NUM_PHASES_COEFF 33`, `convert_filter_s1_10_to_s1_12`.
- Dependencies: `dc_spl_types.h`.
- Integration role: shared definition point for coefficient table sizing and the conversion helper.
- Risks: `NUM_PHASES_COEFF` is part of the implicit filter-table ABI; changing it would ripple through all static filter assets.
- Study notes: tiny file, but it anchors the coefficient table shape used by generated filters.
