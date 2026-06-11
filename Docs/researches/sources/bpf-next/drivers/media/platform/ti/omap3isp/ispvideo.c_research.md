# Research: sources/bpf-next/drivers/media/platform/ti/omap3isp/ispvideo.c

Source group: `group-002222-bfb945dd41b3`
Grouped report: `Docs/researches/groups/group-002222-bfb945dd41b3_research.md`

## `sources/bpf-next/drivers/media/platform/ti/omap3isp/ispvideo.c`
Purpose: generic V4L2 video-node implementation for the OMAP3 ISP, handling format translation, vb2 queueing, media-pipeline startup/shutdown, buffer completion, selection forwarding, and file/ioctl operations.

Important symbols/configuration: the static `formats[]` table maps media-bus codes to memory pixel formats, bit widths, and bytes-per-pixel. `isp_video_mbus_to_pix()` and `isp_video_pix_to_mbus()` are the conversion core. Streaming is coordinated through `isp_video_buffer_queue()`, `isp_video_start_streaming()`, `omap3isp_video_buffer_next()`, `isp_video_streamon()`, and `isp_video_streamoff()`.

Dependencies: vb2 DMA-contig, media controller pipeline APIs, V4L2 subdev calls, OMAP ISP power helpers, and `isp_pipeline` state from the header. It also reaches into device-specific subdevs to discover the external source and `V4L2_CID_PIXEL_RATE`.

Integration role: this is the reusable capture/output node layer used by ISP functional blocks such as the resizer. It translates between user-facing video devices and subdev pad formats while also owning the pipeline state machine for start/stop and frame numbering.

Risks: streaming behavior differs between sensor-to-memory and memory-to-memory modes, and that split is encoded indirectly via `pipe->input`. Format checking happens against remote subdev active formats; mismatches reject stream start. There is a visible declaration/definition gap: `omap3isp_video_remote_pad()` is declared in the header but not defined in this subset.

Study notes: understand `formats[]`, then buffer queueing/completion, then `isp_video_streamon()` pipeline assembly. Most other ioctls are straightforward wrappers around those core paths.
