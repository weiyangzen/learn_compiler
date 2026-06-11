# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/dsc/dcn35/dcn35_dsc.h

Source group: `group-001420-d27adef62e20`
Grouped report: `Docs/researches/groups/group-001420-d27adef62e20_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/dsc/dcn35/dcn35_dsc.h`
Purpose: thin DCN3.5 extension header over DCN2.0 DSC definitions. Important symbols: `DSC_REG_LIST_SH_MASK_DCN35`, `DSC_FIELD_LIST_DCN35`, `struct dcn35_dsc_shift/mask`, `dsc35_construct`, `dsc35_set_fgcg`. Dependencies/integration: piggybacks on `dcn20/dcn20_dsc.h` and adds only the `DSC_FGCG_REP_DIS` field needed for fine-grain clock gating control. Study note: this file signals that DCN3.5 is largely register-compatible with DCN2.0 except for incremental power/clock-gating controls.
