# Research: sources/bpf-next/drivers/gpu/drm/sti/sti_cursor.c

Source group: `group-001805-9b73486ffa3b`
Grouped report: `Docs/researches/groups/group-001805-9b73486ffa3b_research.md`

## `sources/bpf-next/drivers/gpu/drm/sti/sti_cursor.c`
Implements the hardware cursor plane. The hardware accepts CLUT8 data, so `sti_cursor_argb8888_to_clut8()` converts ARGB8888 framebuffer pixels into a DMA pixmap, and `sti_cursor_init()` precomputes a 256-entry ARGB444 CLUT. Atomic check validates size (`1..128`), reallocates the DMA pixmap on size changes, and requires a DMA GEM fb object; atomic update writes AWS/AWE, pixel memory, size, position, CLUT pointer, and triggers `CUR_CTL_CLUT_UPDATE`. Exposes a `cursor` debugfs entry. Dependencies: DMA API, DRM DMA fb helpers, VTG coordinate helpers, shared `sti_plane` state. Risks: per-size reallocation in atomic check, no explicit cleanup for pixmap/CLUT on destroy beyond devm/dma lifetime, and conversion assumes linear CPU-visible DMA buffer contents.
