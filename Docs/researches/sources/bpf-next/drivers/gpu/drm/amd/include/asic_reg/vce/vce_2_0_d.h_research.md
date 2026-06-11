# Research: sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/vce/vce_2_0_d.h

Source group: `group-001560-89516873b31e`
Grouped report: `Docs/researches/groups/group-001560-89516873b31e_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/vce/vce_2_0_d.h`
Purpose: VCE 2.0 register offsets, structurally similar to 1.0 but with revised addresses and a few added controls such as `mmVCE_CGTT_CLK_OVERRIDE`, `mmVCE_LMI_SWAP_CNTL2/3`. Important symbols still cluster around `STATUS`, `VCPU_CNTL`, cache windows, soft reset, dual ring buffers, interrupt registers, UENC clock/DCLK control, and LMI control/swap/cache registers. Integration role: versioned register map for 2.0 ASICs; study note is to compare field presence against 1.0 and 3.0 to see which capabilities became explicit in later masks.
