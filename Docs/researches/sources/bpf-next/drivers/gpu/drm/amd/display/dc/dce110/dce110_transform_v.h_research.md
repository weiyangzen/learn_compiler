# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/dce110/dce110_transform_v.h

Source group: `group-001393-af8aff7eac18`
Grouped report: `Docs/researches/groups/group-001393-af8aff7eac18_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/dce110/dce110_transform_v.h`
- Purpose: declarations for the DCE11 underlay transform and its companion CSC/regamma entry points.
- Important symbols: `LB_TOTAL_NUMBER_OF_ENTRIES`, `LB_BITS_PER_ENTRY`, `dce110_transform_v_construct`, and the exported `dce110_opp_*_v` helpers.
- Dependencies: `../dce/dce_transform.h`, transform/CSC/regamma related base types.
- Integration role: shared header connecting the transform implementation with the CSC and regamma source files.
- Risks: mixes transform and OPP-adjacent declarations in one header, so coupling is fairly tight.
- Study notes: line-buffer constants explain the hard-coded `1712` and `144` used in the scaler implementation.
