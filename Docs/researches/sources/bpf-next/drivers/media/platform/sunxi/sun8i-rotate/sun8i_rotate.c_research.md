# Research: sources/bpf-next/drivers/media/platform/sunxi/sun8i-rotate/sun8i_rotate.c

Source group: `group-002217-acdf774f0321`
Grouped report: `Docs/researches/groups/group-002217-acdf774f0321_research.md`

## `sources/bpf-next/drivers/media/platform/sunxi/sun8i-rotate/sun8i_rotate.c`
Implements the rotate mem2mem driver. Important symbols: `rotate_device_run` configures global mode/flip/rotation, derives per-plane addresses and pitches with `rotate_calc_addr_pitch`, and starts the job; ioctls manage format negotiation with automatic capture-format derivation from source plus rotation angle; controls expose `HFLIP`, `VFLIP`, and `ROTATE`; runtime PM gates clocks/reset. Dependencies: V4L2 mem2mem core, control framework, format table helper, VB2 DMA-contig, IRQ completion. Risks: `rotate_open` calls `rotate_set_cap_format` before `ctx->dev` is assigned, output uses only low address registers (`ADDRH*` forced to zero), and `rotate_set_cap_format` may reject capture changes once the queue is busy. Study note: capture format is partly synthetic, especially for YUV input where output is forced to `V4L2_PIX_FMT_YUV420`.
