# Research: sources/bpf-next/drivers/media/test-drivers/vivid/vivid-kthread-cap.c

Source group: `group-002237-7fcc3db1073b`
Grouped report: `Docs/researches/groups/group-002237-7fcc3db1073b_research.md`

## `sources/bpf-next/drivers/media/test-drivers/vivid/vivid-kthread-cap.c`
Shared capture-side execution engine for video, VBI, and metadata streaming. It contains the nontrivial loopback data path: rectangle precomputation, plane address calculation, coarse Bresenham-style scaling, optional framebuffer/OSD blending, test-pattern fallback, per-frame OSD text generation, frame-period calculation, and the `vivid_thread_vid_cap()` scheduler that drives `vivid_thread_vid_cap_tick()`. Integration points are wide: VB2 active queues, request API, control handlers, capture timestamps, loopback from output devices, VBI/meta fill helpers, and TPG state. Risks/study notes: timestamps are assigned after `vb2_buffer_done()`, loopback intentionally falls back to a noise frame if cross-instance locking fails, and the copy/blend geometry path is complex enough that crop/compose/overlay interactions are the main area to trace carefully.
