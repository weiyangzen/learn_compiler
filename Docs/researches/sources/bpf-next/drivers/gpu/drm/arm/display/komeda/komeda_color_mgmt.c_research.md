# Research: sources/bpf-next/drivers/gpu/drm/arm/display/komeda/komeda_color_mgmt.c

Source group: `group-001610-91f23392ea2e`
Grouped report: `Docs/researches/groups/group-001610-91f23392ea2e_research.md`

## `sources/bpf-next/drivers/gpu/drm/arm/display/komeda/komeda_color_mgmt.c`
- Purpose: color-management coefficient generation for YUV->RGB conversion, forward gamma LUT compression, and CTM conversion.
- Important symbols/configuration: static coefficient tables for BT601/709/2020; `komeda_select_yuv2rgb_coeffs`; sectorized LUT compression via `drm_lut_to_coeffs`; exported `drm_lut_to_fgamma_coeffs` and `drm_ctm_to_coeffs`.
- Dependencies/integration: used by D71 layer/improc programming when color-management state changes.
- Risks/study notes: returns `NULL` for unknown YUV encodings, so callers rely on DRM state selecting supported encodings. The LUT compression is hardware-specific: it samples fixed sector boundaries rather than uploading the full DRM LUT.
