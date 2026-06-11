# Research: sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/vce/vce_4_0_offset.h

Source group: `group-001560-89516873b31e`
Grouped report: `Docs/researches/groups/group-001560-89516873b31e_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/vce/vce_4_0_offset.h`
Purpose: VCE 4.0 register offsets plus `BASE_IDX`, organized by block base addresses and significantly expanded versus older VCE generations. Important symbols include nine VCPU cache window pairs, three ring buffers, system interrupts, richer LMI BAR programming (`64BIT_BAR0..7`, `40BIT_BAR0..7`), MMSCH virtualization registers, and `mmVCE_HW_VERSION`. Study notes: this file is the coordinate system for the much larger `vce_4_0_sh_mask.h`; risks are block/base confusion and the need to distinguish plain offset values from the commented block base addresses.
