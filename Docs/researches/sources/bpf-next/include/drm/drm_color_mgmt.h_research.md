# Research: sources/bpf-next/include/drm/drm_color_mgmt.h

Source group: `group-003716-667ffd2f65d2`
Grouped report: `Docs/researches/groups/group-003716-667ffd2f65d2_research.md`

## `sources/bpf-next/include/drm/drm_color_mgmt.h`
- Purpose: shared color-management helpers for LUT/CTM conversion, standard color properties, LUT validation, and gamma/palette programming.
- Important symbols: inline converters `drm_color_lut_extract()` and `drm_color_lut32_extract()`, CTM converter `drm_color_ctm_s31_32_to_qm_n()`, CRTC color-mgmt enable/setup helpers, LUT-size helpers, enums for `drm_color_encoding` and `drm_color_range`, property creator `drm_plane_create_color_properties()`, LUT-test flags (`DRM_COLOR_LUT_EQUAL_CHANNELS`, `DRM_COLOR_LUT_NON_DECREASING`), validators (`drm_color_lut_check`, `drm_color_lut32_check`), and gamma/palette load/fill helpers.
- Dependencies: `linux/ctype.h`, `linux/math64.h`, `drm_property.h`, and `struct drm_color_lut`/`drm_color_lut32` from DRM UAPI types.
- Integration role: centralizes user-to-hardware numeric conversions and common standard property exposure so drivers can implement color pipelines with consistent ABI semantics.
- Risks: numeric precision matters. Bit-precision conversion rules intentionally follow OpenGL fixed-point semantics; deviating in drivers would create user-visible mismatches. LUT blob lengths must match the expected element struct size. Validation flags encode hardware limitations that drivers must choose correctly.
- Study notes: this file bridges abstract userspace color properties and concrete hardware tables. The helpers for loading 888/565/555 gamma or 332/8-bit palettes show the subsystem still supports a wide range of legacy hardware formats.
