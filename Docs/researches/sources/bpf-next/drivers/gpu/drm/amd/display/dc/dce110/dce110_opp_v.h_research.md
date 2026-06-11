# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/dce110/dce110_opp_v.h

Source group: `group-001393-af8aff7eac18`
Grouped report: `Docs/researches/groups/group-001393-af8aff7eac18_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/dce110/dce110_opp_v.h`
- Purpose: declaration header for the DCE11 underlay OPP constructor.
- Important symbols: `dce110_opp_v_construct(struct dce110_opp *, struct dc_context *)`.
- Dependencies: `dc_types.h`, `opp.h`, `core_types.h`.
- Integration role: included by resource code that creates/configures the underlay OPP object.
- Risks: no underlay-specific API beyond construction; behavior is intentionally opaque behind base interfaces.
- Study notes: comment hints at “underlay callbacks” but none are declared here.
