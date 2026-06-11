# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/gpio/ddc_regs.h

Source group: `group-001421-f9a7a742f5e0`
Grouped report: `Docs/researches/groups/group-001421-f9a7a742f5e0_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/gpio/ddc_regs.h`
Shared macro layer for synthesizing DDC register/shift/mask tables across ASIC families. Important symbols are `DDC_REG_LIST*`, `DDC_MASK_SH_LIST*`, `struct ddc_registers`, and `struct ddc_sh_mask`; these encode both classic GPIO DDC registers and newer DCN2 AUX-control fields. Integration is via inclusion into factory files that predefine `REG`/`SF_DDC`; risks are macro brittleness and one visibly suspicious unused helper, `ddc_i2c_clk_regs_dcn2`, whose expansion does not match the two-argument `DDC_REG_LIST_DCN2` form.
