# Research: sources/bpf-next/drivers/gpu/drm/qxl/qxl_draw.c

Source group: `group-001770-172f0966dba1`
Grouped report: `Docs/researches/groups/group-001770-172f0966dba1_research.md`

## `sources/bpf-next/drivers/gpu/drm/qxl/qxl_draw.c`
- Builds QXL draw commands for dirty framebuffer updates by packaging clipped source image data into a `QXL_DRAW_COPY` drawable.
- Important symbols: `alloc_clips()`, `drawable_set_clipping()`, `make_drawable()`, `qxl_draw_dirty_fb()`.
- Dependencies: release allocator, image allocator/init code, BO mapping helpers, DRM clip rectangles, and QXL drawable/image ABI structs.
- Integration role: main software blit path from a DRM framebuffer into the virtual device command stream.
- Risks/study notes: `qxl_draw_dirty_fb()` mutates the first incoming clip rectangle in place when applying `dumb_shadow_offset`; that is safe only if callers treat the clip array as disposable. It computes one bounding image for all clips, so sparse clip sets can over-copy data.
