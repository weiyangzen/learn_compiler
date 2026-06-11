# Research: sources/bpf-next/drivers/gpu/drm/loongson/loongson_module.c

Source group: `group-001703-b02815f48ded`
Grouped report: `Docs/researches/groups/group-001703-b02815f48ded_research.md`

## `sources/bpf-next/drivers/gpu/drm/loongson/loongson_module.c`
Purpose: module entry/exit and module parameters for the Loongson driver. Important symbols are the `modeset` and `vblank` parameters, `loongson_module_init()`, and `lsdc_pci_driver` registration gating via `video_firmware_drivers_only()`. Integration role: this is standard PCI DRM module glue; `loongson_vblank` is a visible runtime/configuration switch consumed later by the driver.
