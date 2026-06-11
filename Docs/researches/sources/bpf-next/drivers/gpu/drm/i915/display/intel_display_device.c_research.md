# Research: sources/bpf-next/drivers/gpu/drm/i915/display/intel_display_device.c

Source group: `group-001653-4f6df4e31c63`
Grouped report: `Docs/researches/groups/group-001653-4f6df4e31c63_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/display/intel_display_device.c`
- Purpose: platform/device description database plus display-device probe/runtime-init logic.
- Important symbols/configuration: large `platform_desc`/`subplatform_desc` tables; macros building common feature sets (`I830_DISPLAY`, `GEN3_DISPLAY`, `XE_D_DISPLAY`, `XE_LPD_FEATURES`, etc.); PCI ID map `intel_display_ids[]`; GMD-ID based map `gmdid_display_map[]`; probe flow in `intel_display_device_probe()`; runtime fuse/capability adjustment in `__intel_display_device_info_runtime_init()`.
- Dependencies: PCI, DRM print/color headers, Intel PCI ID headers, display register access (`intel_de_read()`), display workarounds, params, opregion, step decoding.
- Integration role: converts raw PCI/GMD identity into `intel_display_device_info`, runtime feature masks, stepping, port/pipe/transcoder availability, scaler/sprite counts, and final enable/disable decisions. This is the hardware-capability root for most `HAS_*` macros.
- Risks: table maintenance is delicate; feature defaults, port masks, and stepping maps can drift from hardware reality; GMD probing depends on MMIO read success; runtime init may zero the whole runtime-info struct on fused-off/no-display detection, so downstream code must respect `HAS_DISPLAY()`.
- Study notes: separate static defaults from runtime overrides. The most valuable reading path is `intel_display_device_probe()` then `intel_display_device_info_runtime_init()`.
