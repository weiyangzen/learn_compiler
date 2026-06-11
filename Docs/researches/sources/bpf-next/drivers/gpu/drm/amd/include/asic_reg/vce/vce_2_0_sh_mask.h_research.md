# Research: sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/vce/vce_2_0_sh_mask.h

Source group: `group-001560-89516873b31e`
Grouped report: `Docs/researches/groups/group-001560-89516873b31e_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/vce/vce_2_0_sh_mask.h`
Purpose: bit masks/shifts for the VCE 2.0 offsets. Important symbols cover status, VCPU control/cache windows, one soft-reset bit, two ring buffers, UENC DMA clocks, trap interrupt control, LMI cache/coherency/swap fields, and `LMI_SWAP_CNTL2/3` additions. Dependencies/integration: intended to be used with `vce_2_0_d.h`; risk is that coverage is still selective, so not every offset in the `_d.h` file has a corresponding field macro here.
