# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/dce/dce_opp.h

Source group: `group-001391-3c7e0459a6bb`
Grouped report: `Docs/researches/groups/group-001391-3c7e0459a6bb_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/dce/dce_opp.h`
- Purpose: register schema, field lists, object definition, and public formatter/OPP APIs for DCE OPP blocks.
- Important symbols: `OPP_*_REG_LIST` and `OPP_COMMON_MASK_SH_LIST_*` macros by generation, `OPP_REG_FIELD_LIST(type)`, `dce_opp_registers`, `dce_opp_shift`, `dce_opp_mask`, `struct dce110_opp`, and constructors/destructor.
- Dependencies/integration: depends on `dc_types.h`, `opp.h`, and `core_types.h`; this is the binding layer between generation-specific register definitions and `dce_opp.c`.
- Risks/study notes: DCE120 uses fully qualified field names (`FMT0_*`) instead of the generic DCE naming used elsewhere, so field-table mixups would be easy. The header exposes only formatter-related behavior; LUT/regamma symbols hinted by constants in the `.c` file are not surfaced here.
