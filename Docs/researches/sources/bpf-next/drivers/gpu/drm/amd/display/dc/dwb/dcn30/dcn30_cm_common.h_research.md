# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/dwb/dcn30/dcn30_cm_common.h

Source group: `group-001420-d27adef62e20`
Grouped report: `Docs/researches/groups/group-001420-d27adef62e20_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/dwb/dcn30/dcn30_cm_common.h`
Purpose: shared color-management helper declarations for DCN3 DWB OGAM programming. Important symbols: `TF_HELPER_REG_FIELD_LIST_DCN3`, `struct DCN3_xfer_func_shift/mask`, `struct dcn3_xfer_func_reg`, and helper prototypes such as `cm_helper_program_gamcor_xfer_func` and `cm3_helper_translate_curve_to_hw_format`. Dependencies/integration: extends `dcn10_cm_common.h` abstractions with extra fields (`field_region_start_base`, `field_offset`) needed by DWB OGAM RAM programming. Study note: this header is utility-only; the real programming flow appears in `dcn30_dwb_cm.c`.
