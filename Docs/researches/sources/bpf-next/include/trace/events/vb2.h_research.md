# Research: sources/bpf-next/include/trace/events/vb2.h

Source group: `group-003860-4d36496ba33d`
Grouped report: `Docs/researches/groups/group-003860-4d36496ba33d_research.md`

## `sources/bpf-next/include/trace/events/vb2.h`
- Purpose: generic videobuf2 tracepoints for queueing/dequeueing/completion.
- Important symbols/config: `vb2_event_class` captures queue owner, queue depth, driver-owned count, buffer index/type, first-plane `bytesused`, and timestamp.
- Dependencies/integration: depends on `videobuf2-core`; complements `v4l2.h` by tracing lower-level buffer-core state.
- Risks/study notes: `bytesused` is taken only from `vb->planes[0]`, so multi-plane interpretation is partial.
