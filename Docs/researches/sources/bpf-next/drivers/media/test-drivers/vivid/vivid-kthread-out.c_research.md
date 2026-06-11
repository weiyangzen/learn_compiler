# Research: sources/bpf-next/drivers/media/test-drivers/vivid/vivid-kthread-out.c

Source group: `group-002237-7fcc3db1073b`
Grouped report: `Docs/researches/groups/group-002237-7fcc3db1073b_research.md`

## `sources/bpf-next/drivers/media/test-drivers/vivid/vivid-kthread-out.c`
Shared output-side scheduler for video, VBI, and metadata output queues. `vivid_thread_vid_out()` computes output pacing from `timeperframe_vid_out`, maintains sequence counters and time wrapping, while `vivid_thread_vid_out_tick()` dequeues buffers, applies request state, processes sliced VBI or metadata, timestamps/completes buffers, and intentionally leaves one video buffer queued to support video loopback. Dependencies include VB2, V4L2 request/ctrl APIs, VBI/meta helpers, and output-side control grabbing. Main risk is that one thread/services three queue types and one-buffer retention is semantic, so ordering bugs affect loopback correctness.
