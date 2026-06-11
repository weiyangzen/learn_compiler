# Research: sources/bpf-next/drivers/media/platform/st/sti/bdisp/bdisp-hw.c

Source group: `group-002215-24b8362bbe5f`
Grouped report: `Docs/researches/groups/group-002215-24b8362bbe5f_research.md`

## `sources/bpf-next/drivers/media/platform/st/sti/bdisp/bdisp-hw.c`
- Purpose: low-level BDISP blitter programming layer. It owns hardware reset/IRQ ack, DMA-backed node/filter allocation, scale-factor computation, and node construction for each blit request.
- Important symbols: `MAX_SRC_WIDTH` and `MAX_VERTICAL_STRIDES` drive source splitting; `struct bdisp_op_cfg` captures derived operation state; `bdisp_h_spec[]`/`bdisp_v_spec[]` are baked filter coefficient tables indexed by 6.10 fixed-point scale increments; `bdisp_hw_update()` is the execution entry point.
- Dependencies: relies on `bdisp.h` context/device structures, `bdisp-reg.h` register/bit definitions, and conversion matrices/filter metadata from `bdisp-filter.h`. Uses kernel DMA API, V4L2 pixel formats, and MMIO helpers (`readl`/`writel`).
- Integration role: `bdisp-v4l2.c` prepares buffers and calls `bdisp_hw_reset()` then `bdisp_hw_update()`. This file turns V4L2 frame/crop/flip state into one or more hardware nodes linked through `nip`, then starts AQ1 processing.
- Risks: filter DMA storage is global static state, so allocation/free is device-global rather than per-context; scale arithmetic truncates with integer math and rejects extreme ratios; interlaced handling is “top field only” and halves vertical increment in place; wide-frame splitting assumes at most two vertical strides.
- Study notes: `bdisp_hw_build_node()` is the core routine worth tracing first. It simultaneously handles RGB/YUV conversion, planar/semi-planar routing, 4:2:0 chroma resampling, crop offsets, and flip-adjusted destination coordinates.
