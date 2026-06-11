# Research: sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/vce/vce_3_0_sh_mask.h

Source group: `group-001560-89516873b31e`
Grouped report: `Docs/researches/groups/group-001560-89516873b31e_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/vce/vce_3_0_sh_mask.h`
Purpose: VCE 3.0 field definitions, largely extending 2.0 with 3rd-ring support and extra status metadata. Important symbols add `VCE_STATUS__VCE_CONFIGURATION` and `__VCE_INSTANCE_ID`, `VCE_RB_ARB_CTRL__VCE_CGTT_OVERRIDE`, and `VCE_RB_*3` masks, while retaining the earlier LMI/UENC/interrupt/cache fields. Study notes: this header is useful for understanding the evolutionary path into VCE 4.0, where these configuration/instance concepts and multi-ring support become more explicit.
