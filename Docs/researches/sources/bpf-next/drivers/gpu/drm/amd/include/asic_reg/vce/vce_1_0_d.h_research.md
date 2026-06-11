# Research: sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/vce/vce_1_0_d.h

Source group: `group-001560-89516873b31e`
Grouped report: `Docs/researches/groups/group-001560-89516873b31e_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/vce/vce_1_0_d.h`
Purpose: VCE 1.0 register address map, giving MMIO offsets for clock gating, LMI/cache control, ring buffers, soft reset, status, interrupts, VCPU cache windows, and a few firmware-related registers. Important symbols include `mmVCE_STATUS`, `mmVCE_VCPU_CNTL`, `mmVCE_RB_*`, `mmVCE_SYS_INT_*`, `mmVCE_LMI_*`, `mmVCE_UENC_*`, and firmware controls like `mmVCE_FW_REG_STATUS`. Dependencies/integration: this header is only offsets, so practical use depends on a matching mask header such as `vce_1_0_sh_mask.h`; risk is that several registers alias the same address for ACK vs STATUS semantics (`mmVCE_SYS_INT_ACK`/`STATUS` both `0x8341`), which makes call-site intent important.
