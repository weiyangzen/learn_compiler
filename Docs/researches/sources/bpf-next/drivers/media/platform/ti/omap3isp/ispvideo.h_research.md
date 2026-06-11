# Research: sources/bpf-next/drivers/media/platform/ti/omap3isp/ispvideo.h

Source group: `group-002222-bfb945dd41b3`
Grouped report: `Docs/researches/groups/group-002222-bfb945dd41b3_research.md`

## `sources/bpf-next/drivers/media/platform/ti/omap3isp/ispvideo.h`
Purpose: exposes video-node data structures, format metadata, pipeline state bits, DMA queue flags, and public video helpers.

Important symbols/configuration: `struct isp_format_info`, `enum isp_pipeline_stream_state`, `enum isp_pipeline_state`, `struct isp_pipeline`, `isp_pipeline_ready()`, `struct isp_buffer`, `enum isp_video_dmaqueue_flags`, `struct isp_video_operations`, `struct isp_video`, and `struct isp_video_fh`.

Dependencies: V4L2/media core headers plus forward declarations for ISP device types.

Integration role: central shared header for every ISP block that exposes a video node. It defines how pipeline readiness is computed and how buffer completion/state propagation is represented across modules.

Risks: pipeline state is a bitmask shared across contexts and modules; misuse can stall or mis-restart streaming. `struct isp_video` mixes media object state, queue state, and pipeline state, which is powerful but dense.

Study notes: `isp_pipeline_ready()` and `dmaqueue_flags` are the most important small helpers because several modules depend on their exact semantics.
