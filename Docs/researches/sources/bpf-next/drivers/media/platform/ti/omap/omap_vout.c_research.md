# Research: sources/bpf-next/drivers/media/platform/ti/omap/omap_vout.c

Source group: `group-002220-de733026503a`
Grouped report: `Docs/researches/groups/group-002220-de733026503a_research.md`

## `sources/bpf-next/drivers/media/platform/ti/omap/omap_vout.c`
Purpose: legacy OMAP V4L2 video-output driver that binds DSS overlays to a `video_device`, exposes format/crop/overlay ioctls, and runs streaming through `vb2` plus DSS interrupt-driven page flips.

Important symbols/configuration:
- `omap_formats[]` defines supported output pixel formats: `RGB565`, `RGB32`, `RGB24`, `YUYV`, `UYVY`.
- Module params `vid1_static_vrfb_alloc`, `vid2_static_vrfb_alloc`, and `debug` control VRFB preallocation and verbose logging.
- `omap_vout_try_format()`, `video_mode_to_dss_mode()`, `omapvid_setup_overlay()`, and `omapvid_init()` are the core format-to-overlay configuration path.
- `omap_vout_isr()` is the streaming hot path: complete current buffer, dequeue next one, compute target address, reprogram overlay, and apply DSS changes.
- `omap_vout_vb2_*` implements queue sizing, DMA address capture, optional VRFB preparation, stream start/stop, and cleanup.

Dependencies/integration:
- Depends on V4L2 core, `vb2_dma_contig`, DSS overlay/manager APIs, and VRFB helpers from `omap_vout_vrfb.*`.
- Uses utility policy from `omap_voutlib.*` for crop/window/default format behavior.
- Probe path enumerates DSS displays/overlays, enables displays, creates one or two V4L2 output nodes, and optionally enables VRFB on OMAP24xx/34xx.

Risks:
- Streaming and ISR logic are stateful and lock-sensitive; `cur_frm`, `next_frm`, `dma_queue`, and `first_int/field_id` transitions are easy regression points.
- Rotation support is explicitly incompatible with `RGB24` packed mode and depends on VRFB availability.
- Error paths in `start_streaming()` partially unwind live DSS state and queued buffers; changes here need careful verification.

Study notes:
- Read this together with `omap_voutdef.h` for state layout and `omap_vout_vrfb.c` for rotated-buffer handling.
- The driver maps V4L2 overlay concepts onto DSS manager settings such as chromakey, global alpha, and display timing-derived positioning.
