# Research: sources/bpf-next/drivers/gpu/drm/qxl/qxl_dumb.c

Source group: `group-001770-172f0966dba1`
Grouped report: `Docs/researches/groups/group-001770-172f0966dba1_research.md`

## `sources/bpf-next/drivers/gpu/drm/qxl/qxl_dumb.c`
- Implements dumb-buffer allocation for userspace KMS clients.
- `qxl_mode_dumb_create()` computes pitch/size, maps 16bpp to `SPICE_SURFACE_FMT_16_565` and 32bpp to `SPICE_SURFACE_FMT_32_xRGB`, creates a CPU-domain GEM object, marks it `is_dumb`, and returns handle/pitch.
- Dependencies: GEM object creation helpers and QXL surface-format enums.
- Integration role: entrypoint for generic dumb clients, later paired with shadow-surface handling in `qxl_display.c`.
- Risk/study note: pitch/size arithmetic is straightforward and visible, with no overflow checks in this file.
