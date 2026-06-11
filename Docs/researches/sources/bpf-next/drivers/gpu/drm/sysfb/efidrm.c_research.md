# Research: sources/bpf-next/drivers/gpu/drm/sysfb/efidrm.c

Source group: `group-001808-1d45dafe31c4`
Grouped report: `Docs/researches/groups/group-001808-1d45dafe31c4_research.md`

## `sources/bpf-next/drivers/gpu/drm/sysfb/efidrm.c`
Purpose: DRM wrapper for EFI framebuffer devices, using `screen_info` plus EFI memory attributes to choose a safe mapping method.

- Important symbols: `efidrm_get_format_si()` maps `screen_info` pixel format to DRM formats; `efidrm_get_mem_flags()` intersects EFI memory attributes with preferred mappings; `efidrm_device_create()` validates geometry, optionally attaches EDID, acquires aperture, chooses WC/UC/WT/WB mapping path, and builds the fixed KMS pipeline.
- Dependencies: EFI memmap helpers, sysfb helpers, screen_info/sysfb platform data, DRM shmem/fbdev helpers.
- Integration role: firmware framebuffer takeover path for EFI systems without native DRM yet.
- Risks/study notes: mapping strategy changes between `ioremap*` and `memremap` depending on EFI attributes; failure to get a request_mem_region is only warned, not fatal, mirroring other sysfb drivers.
