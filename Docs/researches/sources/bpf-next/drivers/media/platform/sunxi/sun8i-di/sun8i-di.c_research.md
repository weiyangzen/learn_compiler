# Research: sources/bpf-next/drivers/media/platform/sunxi/sun8i-di/sun8i-di.c

Source group: `group-002217-acdf774f0321`
Grouped report: `Docs/researches/groups/group-002217-acdf774f0321_research.md`

## `sources/bpf-next/drivers/media/platform/sunxi/sun8i-di/sun8i-di.c`
Implements the mem2mem deinterlace/scaler driver. Important symbols: `deinterlace_device_run` programs all hardware registers for source/destination/previous-field buffers and neutral scaler coefficients, `deinterlace_irq` manages two-field output sequencing and previous-frame retention, format ioctls only allow `NV12`/`NV21`, and streaming setup allocates two coherent flag buffers plus runtime-PM enables the hardware. Dependencies: V4L2 mem2mem core, VB2 DMA-contig, IRQ-driven completion, clocks/reset/runtime PM. Risks: destination readiness requires two dst buffers per source, `addr` for previous frame is only initialized if `ctx->prev` exists, and hardware programming assumes contiguous Y and UV planes within a single vb2 plane allocation. Study note: this driver uses field-by-field stateful processing rather than one-buffer-in/one-buffer-out stateless mem2mem.
