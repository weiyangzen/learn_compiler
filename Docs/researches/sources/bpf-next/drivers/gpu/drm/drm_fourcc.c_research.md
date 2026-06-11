# Research: sources/bpf-next/drivers/gpu/drm/drm_fourcc.c

Source group: `group-001631-23fabd411282`
Grouped report: `Docs/researches/groups/group-001631-23fabd411282_research.md`

## `sources/bpf-next/drivers/gpu/drm/drm_fourcc.c`
- Purpose: central DRM pixel-format metadata and legacy-fb-format translation layer.
- Important symbols:
  - `drm_mode_legacy_fb_format()` maps legacy `(bpp, depth)` pairs to DRM fourcc.
  - `drm_driver_legacy_fb_format()` applies driver mode-config quirks for host byte order and preferred XBGR 30bpp.
  - `drm_driver_color_mode_format()` maps fbdev command-line color modes to fourcc.
  - `__drm_format_info()` is the static format table for many RGB and YUV formats.
  - Query helpers: `drm_format_info()`, `drm_get_format_info()`, `drm_format_info_block_width/height/bpp/min_pitch()`.
- Dependencies: DRM mode-config quirks, format table consumers throughout framebuffer and plane code.
- Integration role: foundational metadata source used by framebuffer validation, plane address math, fbdev sizing, and format conversion helpers.
- Risks:
  - Unsupported formats return `NULL` internally; public `drm_format_info()` also emits a warning.
  - `drm_get_format_info()` lets drivers override metadata via mode-config callback, so downstream logic may depend on driver-specific format info rather than the static table.
  - Some formats have `cpp == 0` and rely on block geometry instead; callers must use the proper helpers, not assume `cpp`.
- Study notes: the table carries more than bpp: subsampling, block dimensions, number of planes, alpha/YUV/indexed flags, and modifier-sensitive callers may bypass the static table.
