# Research: sources/bpf-next/drivers/gpu/drm/fsl-dcu/fsl_dcu_drm_drv.h

Source group: `group-001641-fcce6a86f6ce`
Grouped report: `Docs/researches/groups/group-001641-fcce6a86f6ce_research.md`

## `sources/bpf-next/drivers/gpu/drm/fsl-dcu/fsl_dcu_drm_drv.h`
Purpose: register map and shared device definitions for the FSL DCU driver. Important symbols: DCU register offsets/bitfields (`DCU_MODE_*`, `DCU_INT_*`, `DCU_CTRLDESCLN`, layer format constants), SCFG pixclk definitions, `struct fsl_dcu_soc_data`, and `struct fsl_dcu_drm_device` embedding DRM core objects. Dependencies/integration: included by plane/KMS/output/TCON-facing code to keep hardware programming consistent; study notes: `soc->layer_regs` differentiates VF610 vs LS1021A layer descriptor length, and `irq_lock` exists but is not used in the visible subset.
