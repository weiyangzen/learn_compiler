# Research: sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/vce/vce_3_0_d.h

Source group: `group-001560-89516873b31e`
Grouped report: `Docs/researches/groups/group-001560-89516873b31e_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/vce/vce_3_0_d.h`
Purpose: VCE 3.0 MMIO offset map. Relative to 2.0 it adds a third ring buffer (`mmVCE_RB_*3`) and `mmVCE_UENC_CLOCK_GATING_2`, while keeping the same broad block structure: status/VCPU, rings, clock gating, interrupts, and LMI/cache controls. Integration role: version-specific register addresses for newer encoder hardware; risks are silent breakage if code assumes 2-ring hardware or reuses 2.0 addresses directly.
