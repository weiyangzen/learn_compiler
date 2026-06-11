# Research: sources/bpf-next/drivers/media/platform/renesas/vsp1/vsp1_video.c

Source group: `group-002205-5f6a8d1c40e7`
Grouped report: `Docs/researches/groups/group-002205-5f6a8d1c40e7_research.md`

## `sources/bpf-next/drivers/media/platform/renesas/vsp1/vsp1_video.c`
Primary V4L2 video-node and streaming orchestration layer for VSP1: it owns format try/set for userspace, buffer lifecycle, media-pipeline discovery/building, partition-table setup, cached stream configuration, stream start/stop, suspend/resume, and frame-end buffer completion. Integration spans media graph traversal, V4L2/vb2, DLM, RPF/WPF/subdev state, and `vsp1_pipeline`; study the `pipe_index`/`buffers_ready` convention, the deferred link validation at `streamon`, and the fact that partition chains may degrade to incomplete output if extra display lists cannot be allocated.
