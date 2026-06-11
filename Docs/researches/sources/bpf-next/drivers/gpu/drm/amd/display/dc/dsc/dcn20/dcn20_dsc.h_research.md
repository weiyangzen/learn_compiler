# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/dsc/dcn20/dcn20_dsc.h

Source group: `group-001420-d27adef62e20`
Grouped report: `Docs/researches/groups/group-001420-d27adef62e20_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/dsc/dcn20/dcn20_dsc.h`
Purpose: DCN2.0 DSC hardware description header defining register lists, field maps, per-instance state, and public helper prototypes. Important symbols/configuration: `DSC_REG_LIST_DCN20`, `DSC_REG_LIST_SH_MASK_DCN20`, `DSC_FIELD_LIST_DCN20`, `struct dcn20_dsc_registers`, `struct dcn20_dsc_shift/mask`, `enum dsc_pixel_format`, and `struct dsc_reg_values`. Dependencies/integration: consumed by register-table initializers elsewhere and by `dcn20_dsc.c`; it bridges generic DSC types (`dsc.h`, `dscc_types.h`, `drm_dsc.h`) to ASIC-specific MMIO layouts. Risks/study notes: the macro surface is large and brittle; duplicate-field workarounds (`DSC2_SF`) imply naming collisions in generated headers, so field mapping errors are a maintenance risk.
