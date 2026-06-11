# Research: sources/bpf-next/drivers/media/platform/amlogic/meson-ge2d/ge2d.c

Source group: `group-002179-dc943e173624`
Grouped report: `Docs/researches/groups/group-002179-dc943e173624_research.md`

## `sources/bpf-next/drivers/media/platform/amlogic/meson-ge2d/ge2d.c`
- Purpose: V4L2 mem2mem driver for the Meson GE2D blit/format-conversion block, exposing OUTPUT and CAPTURE queues with crop/compose and flip/rotate controls.
- Important symbols/config: `formats[]` maps supported RGB-family FourCCs to GE2D format/map codes. `ge2d_hw_start()` performs full job programming: soft reset, DMA base/stride setup, format registers, crop/clip windows, ALU copy mode, and command launch. `ge2d_s_ctrl()` implements rotation by translating it into flip/XY-swap state and updating capture geometry.
- Dependencies/integration: Uses `v4l2_m2m`, `vb2_dma_contig`, `regmap`, a single IRQ, and a single clock/reset. It is self-contained and not part of the media-controller graph used by the C3 ISP pipeline.
- Risks/study notes: Several TODOs are explicit: no scaling, limited YUV support, no colorspace conversion, limited alpha handling. `ge2d_isr()` infers job completion from `!GE2D_GE2D_BUSY`; if interrupt behavior differs across SoCs, completion logic is fragile. Rotation changes capture dimensions, and `s_fmt`/control ordering matters because busy queues block some updates. There are a few obvious typos in log strings/comments (`bust`, flipped rev naming) but they do not change core behavior.
