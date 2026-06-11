# Research: sources/bpf-next/drivers/gpu/drm/arm/display/komeda/komeda_kms.c

Source group: `group-001610-91f23392ea2e`
Grouped report: `Docs/researches/groups/group-001610-91f23392ea2e_research.md`

## `sources/bpf-next/drivers/gpu/drm/arm/display/komeda/komeda_kms.c`
- Purpose: DRM device/KMS assembly, atomic commit tail, IRQ hookup, dumb-buffer alignment, and global atomic checking.
- Important symbols/configuration: `komeda_gem_dma_dumb_create`, `komeda_kms_irq_handler`, `komeda_kms_commit_tail`, `komeda_kms_check`, `komeda_kms_attach/detach/shutdown`.
- Dependencies/integration: binds DRM core to `komeda_dev`, private objects, planes, CRTCs, writeback connectors, IRQs, and fbdev DMA helpers.
- Risks/study notes: `komeda_kms_check` deliberately adds all affected planes on each CRTC commit because resource assignment is recomputed globally. The custom `commit_tail` makes hardware-flip completion part of atomic sequencing.
