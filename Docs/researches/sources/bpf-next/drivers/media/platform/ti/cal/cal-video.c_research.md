# Research: sources/bpf-next/drivers/media/platform/ti/cal/cal-video.c

Source group: `group-002219-8dc8ac96fcd6`
Grouped report: `Docs/researches/groups/group-002219-8dc8ac96fcd6_research.md`

## `sources/bpf-next/drivers/media/platform/ti/cal/cal-video.c`
- Purpose: V4L2 video-node layer for CAL capture contexts. It implements ioctl handlers, vb2 queue ops, stream start/stop, and video-device registration/cleanup around `struct cal_ctx`.
- Important symbols: legacy vs media-controller ioctl tables (`cal_ioctl_legacy_ops`, `cal_ioctl_mc_ops`), format helpers (`find_format_by_pix/code`, `cal_calc_format_size`, `cal_mc_try_fmt`), vb2 ops (`cal_queue_setup`, `cal_start_streaming`, `cal_stop_streaming`), and registration/init entry points (`cal_ctx_v4l2_init`, `cal_ctx_v4l2_register`).
- Dependencies: V4L2 core/ioctl/vb2 APIs, media-controller graph helpers, runtime PM, DMA-contig buffers, and CAL core helpers from `cal.c`/`cal.h` such as `cal_ctx_prepare()`, `cal_ctx_start()`, `cal_ctx_stop()`, `cal_camerarx_get_phy_from_entity()`, and the global `cal_formats` table.
- Integration role: this is the userspace-facing capture endpoint. In legacy mode it mirrors subdev formats and controls from `ctx->phy->source`; in MC mode it exposes broader sink-side format negotiation and dynamically links video nodes to PHY source pads.
- Risks: strict format matching in `cal_video_check_format()` can fail streaming if the upstream active-state format drifts; `cal_start_streaming()` assumes at least one queued buffer after vb2 admission; legacy `s_fmt` touches both source and `ctx->phy->subdev`, so format propagation is sensitive to subdev behavior; MC mode clamps locally and relies on graph consistency instead of doing format conversion.
- Study notes: track the two API modes separately, then follow the stream path `vb2 -> cal_start_streaming() -> cal_ctx_prepare() -> cal_ctx_start() -> subdev_enable_streams()`.
