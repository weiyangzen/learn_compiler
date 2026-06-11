# Research: sources/bpf-next/drivers/gpu/drm/verisilicon/vs_primary_plane_regs.h

Source group: `group-001822-e0fdd4cfdda7`
Grouped report: `Docs/researches/groups/group-001822-e0fdd4cfdda7_research.md`

## `sources/bpf-next/drivers/gpu/drm/verisilicon/vs_primary_plane_regs.h`
- Purpose: register offsets and bitfield macros for framebuffer/primary-plane control.
- Important symbols: `VSDC_FB_ADDRESS/STRIDE/CONFIG/SIZE/CONFIG_EX/TOP_LEFT/BOTTOM_RIGHT/BLEND_CONFIG` and associated masks/shifts.
- Integration role: consumed by `vs_primary_plane.c` for programming linear scanout.
- Risks/study notes: `VSDC_FB_CONFIG_TILE_MODE(v)` shifts by 14 while mask is `GENMASK(21, 17)`, which appears inconsistent and is worth verifying against hardware docs.
