# Research: sources/bpf-next/include/trace/trace_custom_events.h

Source group: `group-003860-4d36496ba33d`
Grouped report: `Docs/researches/groups/group-003860-4d36496ba33d_research.md`

## `sources/bpf-next/include/trace/trace_custom_events.h`
- Purpose: meta-generator for defining custom trace events that attach to existing tracepoints but live under the `custom` trace system.
- Important symbols/config: `TRACE_CUSTOM_EVENT`, `DECLARE_CUSTOM_EVENT_CLASS`, and `DEFINE_CUSTOM_EVENT` mirror the normal trace-event pipeline across stages 1-7; final events set `TRACE_EVENT_FL_CUSTOM` and later switch to `TRACE_EVENT_FL_TRACEPOINT` if a matching tracepoint name is found.
- Dependencies/integration: reuses the same stage headers as standard trace events, but substitutes custom raw structs, classes, and registration behavior.
- Risks/study notes: attachment is name-based in `trace_custom_event_*_update()`, so naming mismatches silently prevent binding.
