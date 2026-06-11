# Research: sources/bpf-next/drivers/gpu/drm/loongson/lsdc_drv.c

Source group: `group-001703-b02815f48ded`
Grouped report: `Docs/researches/groups/group-001703-b02815f48ded_research.md`

## `sources/bpf-next/drivers/gpu/drm/loongson/lsdc_drv.c`
Purpose: top-level PCI DRM driver for Loongson LSDC, handling DRM driver registration, mode_config setup, VRAM discovery, TTM/GEM init, MMIO mapping, KMS object bring-up, IRQ/vblank setup, client setup, and suspend/resume/freeze logic. Important symbols are `lsdc_modeset_init`, `lsdc_get_dedicated_vram`, `lsdc_create_device`, `lsdc_pci_probe`, and the PM helpers. Risks/study notes: VRAM discovery assumes a companion GPU at BDF `00:06.0`, so the bring-up path is platform-topology-sensitive; the freeze path manually unpins VRAM BOs before `drm_mode_config_helper_suspend()`, making memory ownership transitions worth studying closely.
