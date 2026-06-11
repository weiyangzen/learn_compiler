# Research: sources/bpf-next/drivers/media/platform/amlogic/c3/isp/c3-isp-capture.c

Source group: `group-002178-e6c32a8b4adf`
Grouped report: `Docs/researches/groups/group-002178-e6c32a8b4adf_research.md`

## `sources/bpf-next/drivers/media/platform/amlogic/c3/isp/c3-isp-capture.c`
- Implements the C3 ISP capture video nodes: supported formats, hardware WRMIFX3 programming, media link validation, VB2 queue operations, video-device registration, and ISR completion.
- `cap_formats[]` is the central format table. It maps upstream media-bus codes to V4L2 capture pixel formats and to hardware register fields such as output mode, plane layout, pixel width, UV swap, and chroma subsampling factors.
- Hardware path:
  - `c3_isp_cap_wrmifx3_buff()` programs DMA base addresses, using a dummy buffer when no user buffer is queued.
  - `c3_isp_cap_wrmifx3_format()` programs size, output mode, plane count, stride, pixel depth, and chroma window registers.
  - `c3_isp_cap_start()` enables the correct WRMIF path; `c3_isp_cap_stop()` disables it.
- Queue/lifecycle path:
  - VB2 buffers are turned into DMA addresses in `c3_isp_vb2_buf_init()`, queued on `pending`, and consumed one at a time by `c3_isp_cap_cfg_buff()`.
  - `c3_isp_cap_done()` timestamps and completes the current buffer from ISR context, then immediately arms the next pending buffer or dummy buffer.
  - Streaming startup starts the media pipeline, allocates the dummy DMA buffer, resumes runtime PM, enables the capture path, and enables the upstream resizer stream.
- Media-controller integration is explicit: `c3_isp_cap_link_validate()` checks the active upstream subdev format against the capture node’s configured width/height/mbus code.
- Risks:
  - `c3_isp_cap_s_fmt_mplane()` updates the active capture format without checking whether the queue is busy; that can let users change format after buffer setup.
  - The driver completes buffers under `buff_lock`; correctness depends on surrounding VB2 locking expectations.
  - Format support is tightly coupled to register definitions and `v4l2_format_info()` semantics, so adding formats requires coordinated updates across software and hardware fields.
- Study note: this file is the sink end of a media pipeline; it assumes resizer/core blocks already establish the source format and merely validates and drains it to memory.
