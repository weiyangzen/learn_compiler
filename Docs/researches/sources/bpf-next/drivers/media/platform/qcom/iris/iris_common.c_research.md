# Research: sources/bpf-next/drivers/media/platform/qcom/iris/iris_common.c

Source group: `group-002197-8ce34f610bfd`
Grouped report: `Docs/researches/groups/group-002197-8ce34f610bfd_research.md`

## `sources/bpf-next/drivers/media/platform/qcom/iris/iris_common.c`
- Purpose: common per-instance helpers for translating VB2 buffers into `iris_buffer`, storing timestamp metadata, and orchestrating streamon/streamoff state transitions.
- Important symbols/config: `iris_vb2_buffer_to_driver()` copies plane-0 metadata into driver state; `iris_process_streamon_input()` / `iris_process_streamon_output()` coordinate power scaling, HFI start/pause/resume, stage/pipe programming, and instance sub-state updates; `iris_session_streamoff()` stops a plane and flushes deferred buffers.
- Dependencies/integration: depends on `iris_hfi_command_ops`, instance state/sub-state mutators, power management, and internal-buffer helpers from `iris_buffer.c`.
- Risks/study notes: streamon output has the densest control flow because it mixes DRC, drain, and first-IPSC recovery; `iris_flush_deferred_buffers()` force-completes deferred userspace buffers with zero payload, so callers rely on sub-state correctness to avoid dropping valid work.
