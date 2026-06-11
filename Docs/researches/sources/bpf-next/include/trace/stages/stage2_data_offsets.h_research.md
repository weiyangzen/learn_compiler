# Research: sources/bpf-next/include/trace/stages/stage2_data_offsets.h

Source group: `group-003860-4d36496ba33d`
Grouped report: `Docs/researches/groups/group-003860-4d36496ba33d_research.md`

## `sources/bpf-next/include/trace/stages/stage2_data_offsets.h`
- Purpose: stage 2 creates per-event offset-calculation structs for dynamic fields.
- Important symbols/config: ordinary fixed fields vanish; dynamic fields expand to `u32 item; const void *item_ptr_`; `TRACE_DEFINE_ENUM` and `TRACE_DEFINE_SIZEOF` are no-ops at this stage.
- Dependencies/integration: used by offset calculator generation in `trace_events.h` and custom-event generation.
- Risks/study notes: only dynamic/relative fields survive this pass, which explains why later assignment code relies on `__data_offsets`.
