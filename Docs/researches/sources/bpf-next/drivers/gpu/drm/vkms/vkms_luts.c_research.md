# Research: sources/bpf-next/drivers/gpu/drm/vkms/vkms_luts.c

Source group: `group-001824-4bd9a138e331`
Grouped report: `Docs/researches/groups/group-001824-4bd9a138e331_research.md`

## `sources/bpf-next/drivers/gpu/drm/vkms/vkms_luts.c`
Purpose: defines three built-in 256-entry color LUTs for VKMS color pipelines: `linear_eotf`, `srgb_eotf`, and `srgb_inv_eotf`. The arrays are grayscale `drm_color_lut` tables, apparently generated offline from Skia-style transfer functions via the referenced `lutgen` tool.

Important symbols/configuration: `linear_array`, `srgb_array`, `srgb_inv_array`; each is wrapped in a `const struct vkms_color_lut` with `.lut_length = LUT_SIZE` and `.channel_value2index_ratio = 0xff00ffll`. All three wrapper objects are `EXPORT_SYMBOL`, so other VKMS objects/modules can consume them directly.

Dependencies/integration: depends on DRM’s `struct drm_color_lut` from `<drm/drm_mode.h>` and local `vkms_color_lut` definitions from `vkms_drv.h`. This file is static data only, but it is part of VKMS’s color-management path and likely feeds plane/CRTC color operations initialized elsewhere.

Risks/study notes: the correctness is entirely in the generated constants; there is no runtime validation. `channel_value2index_ratio` is a contract with LUT lookup code not shown here, so changes must stay synchronized with LUT indexing math. Because values are grayscale and identical across RGB, this file models transfer functions, not gamut transforms or per-channel calibration.
