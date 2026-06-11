# Research: sources/bpf-next/drivers/media/platform/nxp/mx2_emmaprp.c

Source group: `group-002194-9cdf68ff8e96`
Grouped report: `Docs/researches/groups/group-002194-9cdf68ff8e96_research.md`

## `sources/bpf-next/drivers/media/platform/nxp/mx2_emmaprp.c`
Purpose: Older mx2 eMMa-PrP mem2mem V4L2 driver that converts/scales YUYV input to YUV420 output using direct register programming and a simple V4L2 mem2mem queue model.

Important symbols/configuration: Register block macros for `PRP_*`; only two formats are supported in `formats[]` (`V4L2_PIX_FMT_YUYV` output queue, `V4L2_PIX_FMT_YUV420` capture queue); `emmaprp_device_run()` programs source/destination addresses and enables channel 2 output; `emmaprp_irq()` handles completion and bus errors; `vidioc_try_fmt()` bounds dimensions with alignment rules and computes bytesperline/sizeimage.

Dependencies/integration: Uses V4L2 mem2mem, vb2 DMA-contig, platform clocks, IRQ, and a single `video_device`. No media-controller graph integration.

Risks: Very narrow format support; no explicit start/stop vb2 streaming ops, so lifecycle is comparatively minimal. Clock enable/disable is tied to file open/release, not per-stream. Error handling resets hardware on bus errors but still finishes the job, so corruption is possible. `MODULE_AUTHOR` string is malformed in the visible source.

Study notes: This is a legacy-style mem2mem driver compared with the richer i.MX8 ISI implementation; useful as a contrast for minimal mem2mem plumbing.
