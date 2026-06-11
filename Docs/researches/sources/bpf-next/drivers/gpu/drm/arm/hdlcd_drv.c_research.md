# Research: sources/bpf-next/drivers/gpu/drm/arm/hdlcd_drv.c

Source group: `group-001611-7827dee3f1a2`
Grouped report: `Docs/researches/groups/group-001611-7827dee3f1a2_research.md`

## `sources/bpf-next/drivers/gpu/drm/arm/hdlcd_drv.c`
Top-level HDLCD platform/DRM driver: probes resources, validates hardware version, sets mode-config bounds, installs IRQ handling, binds encoder components, manages runtime PM/vblank/polling, and exposes small debugfs counters. Important pieces are `hdlcd_irq()`, `hdlcd_load()`, `hdlcd_setup_mode_config()`, and the component master bind/unbind path in `hdlcd_drm_bind()`/`hdlcd_drm_unbind()`. Integration is classic DRM atomic+fbdev DMA with optional reserved memory; risks/study notes are cleanup ordering across bind failures, the hard 32-bit DMA mask, and dependence on a single remote OF graph endpoint.
