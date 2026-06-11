# Research: sources/bpf-next/drivers/media/test-drivers/vimc/vimc-capture.c

Source group: `group-002235-833065531c28`
Grouped report: `Docs/researches/groups/group-002235-833065531c28_research.md`

## `sources/bpf-next/drivers/media/test-drivers/vimc/vimc-capture.c`
- Purpose: implements the VIMC capture video node with vb2 queueing, format negotiation, pipeline start/stop via `vimc_streamer_s_stream()`, and the terminal `process_frame()` that copies upstream frames into queued capture buffers.
- Risks/study notes: buffer-list handling uses a spinlock even though this virtual driver does not need hard-IRQ safety, explicitly as reference code; `vimc_capture_process_frame()` returns `-EAGAIN` when no buffer is queued, so the streamer thread treats capture starvation as a dropped iteration; `enum_framesizes()` calls `vimc_pix_map_by_code()` on a V4L2 pixel format field, which is worth double-checking because the lookup helper usually expects media-bus codes.
