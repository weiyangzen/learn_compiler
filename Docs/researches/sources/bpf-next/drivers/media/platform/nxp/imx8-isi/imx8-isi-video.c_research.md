# Research: sources/bpf-next/drivers/media/platform/nxp/imx8-isi/imx8-isi-video.c

Source group: `group-002194-9cdf68ff8e96`
Grouped report: `Docs/researches/groups/group-002194-9cdf68ff8e96_research.md`

## `sources/bpf-next/drivers/media/platform/nxp/imx8-isi/imx8-isi-video.c`
Purpose: Capture video node for an ISI pipe, including format tables, vb2 queueing, discard-buffer based ping-pong output handling, controls, ioctls, suspend/resume, and registration.

Important symbols/configuration: `mxc_isi_formats[]` maps media-bus codes and V4L2 fourccs to ISI input/output format selectors, plane counts, subsampling, and encoding; `mxc_isi_format_try()` clamps geometry, normalizes colorspace metadata, computes bytesperline/sizeimage, and handles packed multi-color-plane single-memory-plane layouts; `mxc_isi_video_frame_write_done()` implements the two-buffer hardware ping-pong model plus race handling and fallback discard buffers; `mxc_isi_vb2_prepare_streaming()` acquires the media pipeline and validates that the pipe source format matches the video format before allocating discard buffers.

Dependencies/integration: Uses the pipe subdev as authoritative source-format state, core channel helpers for programming output format/alpha/flip, vb2 DMA-contig for capture buffers, and media pipeline helpers for graph start/stop.

Risks: The frame-completion path is concurrency-heavy and explicitly handles lost/raced frame-end interrupts by skipping completion and adjusting `frame_count`; buffer ordering depends on active/pending/discard list discipline. Format validation is strict and can reject user-configured capture settings if subdev and video node drift.

Study notes: This file contains the most detailed behavioral commentary in the subset; the ping-pong/discard-buffer explanation is the key to understanding runtime buffer ownership.
