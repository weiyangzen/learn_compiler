# Research: sources/bpf-next/drivers/gpu/drm/sysfb/ofdrm.c

Source group: `group-001808-1d45dafe31c4`
Grouped report: `Docs/researches/groups/group-001808-1d45dafe31c4_research.md`

## `sources/bpf-next/drivers/gpu/drm/sysfb/ofdrm.c`
Purpose: Open Firmware display-node DRM wrapper with optional hardware palette/gamma programming for several legacy adapters.

- Important symbols: display parsing helpers for width/height/depth/linebytes/address/EDID/endianness/model detection; `enum ofdrm_model` and `ofdrm_device_funcs` choose palette mapping/write routines for Mach64, Rage, Radeon, GXT2000, Avivo, and QEMU VGA; `ofdrm_device_create()` locates framebuffer memory heuristically from OF resources, maps framebuffer and optional colormap, configures `drm_sysfb_device`, and builds fixed KMS objects; `ofdrm_crtc_helper_atomic_flush()` reloads hardware LUTs on color-management changes.
- Dependencies: OF and optional PCI helpers, sysfb helper library, DRM color-management APIs, device-tree address/resource parsing.
- Integration role: most featureful sysfb frontend here, because it can drive palette/gamma hardware instead of only copying pixels.
- Risks/study notes: framebuffer-base discovery is explicitly heuristic; `ofdrm_find_fb_resource()` loop condition uses `pdev->num_resources` while incrementing `i`, so reading it requires noticing termination relies on `platform_get_resource()` returning NULL; gamma support exists only when a colormap block is found.
