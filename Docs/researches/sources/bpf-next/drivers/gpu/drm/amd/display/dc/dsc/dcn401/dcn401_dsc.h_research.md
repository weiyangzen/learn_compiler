# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/dsc/dcn401/dcn401_dsc.h

Source group: `group-001420-d27adef62e20`
Grouped report: `Docs/researches/groups/group-001420-d27adef62e20_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/dsc/dcn401/dcn401_dsc.h`
Purpose: DCN4.01 DSC register/field description and object layout. Important symbols/configuration: `DSC_REG_LIST_SH_MASK_DCN401`, `struct dcn401_dsc_registers`, `DSC_FIELD_LIST_DCN401`, `struct dcn401_dsc_shift/mask`, `struct dcn401_dsc`, and public ops prototypes. Dependencies/integration: extends the DCN2.0 DSC type universe but introduces new interrupt control/status registers, split memory power controls, output/rate buffer fullness registers, and forward-enable status. Study note: this header is the clearest map of architectural drift from DCN2.x/3.x; compare it side-by-side with `dcn20_dsc.h` to understand what moved in DCN4.
