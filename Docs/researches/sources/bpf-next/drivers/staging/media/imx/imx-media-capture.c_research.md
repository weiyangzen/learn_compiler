# Research: sources/bpf-next/drivers/staging/media/imx/imx-media-capture.c

Source group: `group-003334-0dc19af80255`
Grouped report: `Docs/researches/groups/group-003334-0dc19af80255_research.md`

## `sources/bpf-next/drivers/staging/media/imx/imx-media-capture.c`
- Purpose: generic V4L2 capture video-node wrapper for an upstream i.MX media subdevice; exposes either MC-centric or legacy pre-MC ioctls and owns the `vb2` queue for capture buffers.
- Key symbols: `struct capture_priv` ties `imx_media_video_dev`, source subdev/pad, queue state, inherited controls, and `legacy_api`; `capture_ioctl_ops` vs `capture_legacy_ioctl_ops`; exported helpers `imx_media_capture_device_next_buf()` and `imx_media_capture_device_error()`.
- Format handling: `capture_find_format()`, `__capture_try_fmt()`, and `__capture_legacy_try_fmt()` map media-bus/IPU formats into userspace pixel formats, normalize interlaced field values, and derive `compose` from source dimensions. `capture_validate_fmt()` re-checks source mbus size/colorspace compatibility before stream start.
- Buffering/streaming: `capture_queue_setup()` enforces one-plane buffers and a 64 MiB per-queue cap; queue list `ready_q` is producer/consumer glue between this node and downstream hardware drivers. Start/stop streaming delegates to `imx_media_pipeline_set_stream()` and returns/poisons queued buffers on failure/teardown.
- Dependencies/integration: depends heavily on `imx-media-utils` format tables, `vb2_dma_contig`, V4L2 core, and media-controller graph setup. CSI and other capture-producing subdevices call the exported buffer/error helpers from IRQ/timer paths.
- Risks/study notes: MC and legacy paths differ materially in frame-size/frame-interval/control behavior, so regressions can hide in only one API. `capture_enum_framesizes()` uses placeholder unconstrained ranges in MC mode, and format validity is deferred until stream-on, so graph reconfiguration races are a likely area to inspect.
