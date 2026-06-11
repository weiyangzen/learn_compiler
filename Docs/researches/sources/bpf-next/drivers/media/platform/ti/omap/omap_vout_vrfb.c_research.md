# Research: sources/bpf-next/drivers/media/platform/ti/omap/omap_vout_vrfb.c

Source group: `group-002220-de733026503a`
Grouped report: `Docs/researches/groups/group-002220-de733026503a_research.md`

## `sources/bpf-next/drivers/media/platform/ti/omap/omap_vout_vrfb.c`
Purpose: VRFB support layer for rotated/mirrored OMAP video output, including hidden shadow-buffer allocation, DMA-based copies into VRFB views, and crop-offset math for rotated addressing.

Important symbols/configuration:
- `omap_vout_setup_vrfb_bufs()` requests up to `VRFB_NUM_BUFS` VRFB contexts, sizes the shadow buffer for worst-case tiled dimensions, and optionally preallocates backing memory.
- `omap_vout_vrfb_buffer_setup()` allocates/configures VRFB buffers on stream start and calls `omap_vrfb_setup()` per buffer.
- `omap_vout_prepare_vrfb()` performs the actual DMA interleaved copy from the user queue buffer into the VRFB view, then rewrites `queued_buf_addr[]` to the rotated VRFB physical address.
- `omap_vout_calculate_vrfb_offset()` computes the streaming start offset for crop/rotation/mirroring combinations, accounting for VRFB alignment and special YUV packing rules.

Dependencies/integration:
- Tied to `struct omap_vout_device` fields declared in `omap_voutdef.h`.
- Uses DMAEngine interleaved transfers, VRFB core APIs, and buffer alloc/free helpers from `omap_voutlib.c`.
- Called from `omap_vout.c` during buffer prepare, stream start, and offset calculation.

Risks:
- DMA setup assumes indexed buffers map directly to VRFB contexts; buffer-count/index discipline matters.
- Offset calculations are dense and format-specific; small arithmetic changes can misaddress rotated crops.
- DMA timeout/error handling terminates the channel and fails the queue path, so recoverability depends on upper-layer stream restart.

Study notes:
- The code distinguishes actual bytes per pixel from “virtual” VRFB pixel size via `ps`/`vr_ps`; that distinction is central to understanding YUYV/UYVY rotation.
