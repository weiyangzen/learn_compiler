# Research: sources/bpf-next/drivers/video/fbdev/nvidia/nv_dma.h

Source group: `group-003489-6908c2cf5a43`
Grouped report: `Docs/researches/groups/group-003489-6908c2cf5a43_research.md`

## `sources/bpf-next/drivers/video/fbdev/nvidia/nv_dma.h`
- Purpose: register/method constant header for NVIDIA 2D DMA objects plus submission helper field macros.
- Important symbols: method bases like `SURFACE_FORMAT`, `ROP_SET`, `PATTERN_*`, `CLIP_*`, `BLIT_*`, `RECT_*`, `RECT_EXPAND_*`, `STRETCH_BLIT_*`; depth selectors for 8/16/24-bit paths.
- Dependencies: consumed directly by `nv_accel.c`; naming mirrors hardware FIFO method addresses rather than Linux abstractions.
- Integration role: documents the command ABI that `NVResetGraphics()` and subsequent accel ops push into the DMA ring.
- Risks: many `15:0`-style token macros are documentation-style placeholders, not C values; duplicate macro name `STRETCH_BLIT_CLIP_POINT` appears twice; misuse outside the intended pattern can silently compile incorrectly.
- Study notes: treat this as a hardware method map, not a general-purpose bitfield library; the operative constants for current code paths are mainly surface, ROP, pattern, clip, blit, solid rect, and two-color expand.
