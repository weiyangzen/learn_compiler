# Research: sources/bpf-next/drivers/media/platform/ti/omap/omap_voutdef.h

Source group: `group-002220-de733026503a`
Grouped report: `Docs/researches/groups/group-002220-de733026503a_research.md`

## `sources/bpf-next/drivers/media/platform/ti/omap/omap_voutdef.h`
Purpose: shared definitions and per-device state for the OMAP V4L2 output driver and its VRFB path.

Important symbols/configuration:
- Size/format constants: `VID_MAX_WIDTH/HEIGHT`, `MAX_PIXELS_PER_LINE`, `VRFB_NUM_BUFS`, bytes-per-pixel macros.
- Driver enums: `dss_rotation`, `vout_rotaion_type`, and DMA channel state.
- Core structs: `vid_vrfb_dma`, `omapvideo_info`, `omap2video_device`, `omap_vout_buffer`, and especially `omap_vout_device`.
- Inline helpers `is_rotation_90_or_270()`, `is_rotation_enabled()`, and `calc_rotation()` encode rotation/mirroring policy.

Dependencies/integration:
- Pulls in `videobuf2-dma-contig`, V4L2 controls, DSS, VRFB, and DMAEngine headers.
- `omap_vout_device` aggregates V4L2 queue state, DSS overlay state, VRFB contexts, ISR queue bookkeeping, and crop/format configuration used across all `.c` files.

Risks:
- `omap_vout_device` mixes userspace-visible state, ISR-owned state, and VRFB resources; lifecycle bugs will usually involve this struct.
- `MAC_VRFB_CTXS` and `VRFB_NUM_BUFS` are both 4; callers implicitly rely on that consistency.

Study notes:
- Start here before reading `omap_vout.c`; nearly every field touched in ioctl/ISR paths is declared here.
