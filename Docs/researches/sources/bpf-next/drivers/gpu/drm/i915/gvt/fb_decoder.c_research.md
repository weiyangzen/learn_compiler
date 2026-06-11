# Research: sources/bpf-next/drivers/gpu/drm/i915/gvt/fb_decoder.c

Source group: `group-001686-764232cd00dc`
Grouped report: `Docs/researches/groups/group-001686-764232cd00dc_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/gvt/fb_decoder.c`
- Purpose: decodes guest display plane register state into normalized framebuffer/cursor metadata usable by GVT.
- Important symbols: format tables `bdw_pixel_formats[]`, `skl_pixel_formats[]`, `cursor_pixel_formats[]`; translators `bdw_format_to_drm()`, `skl_format_to_drm()`, `cursor_mode_to_drm()`; `intel_vgpu_get_stride()` applies tiling-generation-specific stride math; `intel_vgpu_decode_primary_plane()` and `intel_vgpu_decode_cursor_plane()` produce filled output structs.
- Dependencies: consumes many display register macros (`DSPCNTR`, `DSPSURF`, `PIPESRC`, `CURCNTR`, etc.), DRM fourcc definitions, generation checks like `GRAPHICS_VER()`, and GPA translation via `intel_vgpu_gma_to_gpa()`.
- Integration role: converts raw virtual display register state into a higher-level description for display virtualization or userspace-facing framebuffer export paths.
- Risks: only the active pipe is considered, using the first enabled pipe; format support is table-limited; stride rules are generation/tile-format specific and log unsupported combinations rather than handling them; invalid GM addresses fail decoding.
- Study notes: primary-plane decoding splits cleanly by pre-gen9 vs gen9+ register encoding, while cursor decoding is mostly mode lookup plus base/position extraction.
