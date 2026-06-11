# Research: sources/bpf-next/drivers/gpu/drm/qxl/qxl_image.c

Source group: `group-001770-172f0966dba1`
Grouped report: `Docs/researches/groups/group-001770-172f0966dba1_research.md`

## `sources/bpf-next/drivers/gpu/drm/qxl/qxl_image.c`
- Encodes raw framebuffer bytes into a `struct qxl_image` plus one data chunk BO for transmission in draw commands.
- Important symbols: `qxl_image_alloc_objects()`, `qxl_image_init_helper()`, `qxl_image_init()`, `qxl_image_free_objects()`.
- Dependencies: release-managed BO allocation, atomic BO page mapping, QXL bitmap/image ABI.
- Integration role: feeds `qxl_draw.c` with host-readable image payloads representing dirty framebuffer regions.
- Risks/study notes: only a single chunk is allocated, so very large images rely on that BO being large enough; only 1/24/32-bit image depths are accepted; `hash` is unused and hints at unfinished caching/dedup ideas.
