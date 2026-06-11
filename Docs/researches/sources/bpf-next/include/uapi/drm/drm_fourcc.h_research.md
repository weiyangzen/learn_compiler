# Research: sources/bpf-next/include/uapi/drm/drm_fourcc.h

Source group: `group-003862-cf87ed4f95d5`
Grouped report: `Docs/researches/groups/group-003862-cf87ed4f95d5_research.md`

## `sources/bpf-next/include/uapi/drm/drm_fourcc.h`

- Purpose: authoritative DRM UAPI catalog for framebuffer pixel formats (`DRM_FORMAT_*`) and format modifiers (`DRM_FORMAT_MOD_*`), plus helper macros for encoding/decoding fourcc and modifier values.
- Important symbols: `fourcc_code()`, `DRM_FORMAT_BIG_ENDIAN`, large families of RGB/YUV/planar/float formats, vendor IDs (`DRM_FORMAT_MOD_VENDOR_*`), modifier helpers (`fourcc_mod_code`, `fourcc_mod_get_vendor`, `fourcc_mod_is_vendor`).
- Configuration/layout model: upper 8 bits of a modifier are vendor namespace; lower 56 bits are vendor-defined payload. Several vendors then define bitfield sub-encodings in UAPI macros, notably NVIDIA block-linear, Broadcom parameterized modifiers, ARM AFBC/AFRC, AMD tile/DCC fields.
- Dependencies/integration: includes `drm.h` for fixed-width types; referenced by modesetting UAPIs such as framebuffer creation in `drm_mode.h`. This header is ABI-critical because userspace and kernel/drivers must agree on exact fourcc/modifier integers.
- Risks: aliasing is explicitly called out as harmful; multi-plane semantics vary by modifier; some formats are only valid with non-linear modifiers; modifier payload bits are vendor-specific and easy to misuse if treated generically.
- Study notes: read in layers: generic fourcc encoding, pixel format families, vendor-ID/modifier framework, then per-vendor layouts. The comments are part of the spec and explain plane count, padding, endianness, compression metadata placement, and pitch/alignment constraints.
