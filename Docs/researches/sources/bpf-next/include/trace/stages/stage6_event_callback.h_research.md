# Research: sources/bpf-next/include/trace/stages/stage6_event_callback.h

Source group: `group-003860-4d36496ba33d`
Grouped report: `Docs/researches/groups/group-003860-4d36496ba33d_research.md`

## `sources/bpf-next/include/trace/stages/stage6_event_callback.h`
- Purpose: stage 6 defines runtime assignment helpers for populating reserved trace/perf buffers.
- Important symbols/config: loc fields are copied from `__data_offsets`; `__assign_str`, `__assign_bitmask`, `__assign_sockaddr`, and relative variants copy payload data into reserved space; `TP_fast_assign(args...)` becomes raw statements.
- Dependencies/integration: shared by normal trace-event callbacks, perf callbacks, and custom-event callbacks.
- Risks/study notes: this is the stage where null-string fallback and copy sizes actually matter; misuse here directly corrupts event payload layout.
