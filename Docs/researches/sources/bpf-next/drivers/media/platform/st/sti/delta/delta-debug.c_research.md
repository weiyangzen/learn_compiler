# Research: sources/bpf-next/drivers/media/platform/st/sti/delta/delta-debug.c

Source group: `group-002215-24b8362bbe5f`
Grouped report: `Docs/researches/groups/group-002215-24b8362bbe5f_research.md`

## `sources/bpf-next/drivers/media/platform/st/sti/delta/delta-debug.c`
- Purpose: human-readable formatting and summary tracing for decoder state.
- Important symbols: `delta_streaminfo_str()`, `delta_frameinfo_str()`, `delta_trace_summary()`.
- Dependencies: `delta.h` for stream/frame/context structures and flags.
- Integration role: used by `delta-v4l2.c` on instance release and for debug logging around format negotiation.
- Risks: string formatting assumes caller-provided buffers; `%4.4s` on fourcc fields is standard but endian-sensitive in logs.
- Study notes: these helpers are read-only and safe entry points to understand which fields matter operationally.
