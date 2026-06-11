# Research: sources/bpf-next/include/trace/events/block.h

Source group: `group-003854-5764cbd91d44`
Grouped report: `Docs/researches/groups/group-003854-5764cbd91d44_research.md`

## `sources/bpf-next/include/trace/events/block.h`
- Purpose: the main block-layer tracepoint header, covering buffer-head activity, request/bio queueing/completion/merging/remapping, plugging, splitting, zone operations, and zoned write plugging.
- Important symbols/configuration: reusable classes `block_buffer`, `block_rq_completion`, `block_rq`, `block_bio`, `block_unplug`, and `block_zwplug` drive a large standard event set. Helpers include `RWBS_LEN` and `IOPRIO_CLASS_STRINGS`. Many print formats use `blk_fill_rwbs()` plus I/O priority decomposition.
- Dependencies/integration: depends on block-layer headers (`blktrace_api.h`, `blkdev.h`, `buffer_head.h`) and task current-comm capture. Event presence partly depends on config such as `CONFIG_BUFFER_HEAD`.
- Integration role: these tracepoints are foundational observability ABI for block I/O, exposing request sectors, sizes, remaps, completion statuses, and zone-specific activity.
- Risks/study notes: this is effectively tracing ABI surface, so field shape stability matters. Some events intentionally use placeholder dynamic `cmd` arrays of size 1 and set them empty, showing compatibility with older blktrace-style formatting without carrying full command payloads.
