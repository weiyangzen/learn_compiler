# Research: sources/bpf-next/include/trace/stages/stage1_struct_define.h

Source group: `group-003860-4d36496ba33d`
Grouped report: `Docs/researches/groups/group-003860-4d36496ba33d_research.md`

## `sources/bpf-next/include/trace/stages/stage1_struct_define.h`
- Purpose: stage 1 macro expansion for generating raw event struct layouts.
- Important symbols/config: maps `__field`, `__array`, `__dynamic_array`, `__string`, `__sockaddr`, and relative variants to actual C struct members; `TP_STRUCT__entry(args...)` becomes a literal member list.
- Dependencies/integration: first pass over event headers in the trace generation pipeline.
- Risks/study notes: dynamic/relative arrays become `u32` locators here, not real buffers; understanding that is necessary to read later stages.
