# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/dwb/dcn35/dcn35_dwb.h

Source group: `group-001420-d27adef62e20`
Grouped report: `Docs/researches/groups/group-001420-d27adef62e20_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/dwb/dcn35/dcn35_dwb.h`
Purpose: DCN3.5 extension header for DWB field maps. Important symbols: `DWBC_COMMON_MASK_SH_LIST_DCN35`, `DWBC_REG_FIELD_LIST_DCN3_5`, `struct dcn35_dwbc_shift/mask`, and constructors/FGCG setter declarations. Dependencies/integration: layers one new field `DWB_FGCG_REP_DIS` on top of DCN3.0 DWB definitions. Study note: the include guard is missing a trailing underscore in the macro name but is internally consistent.
