# Research: sources/bpf-next/drivers/media/platform/qcom/venus/helpers.h

Source group: `group-002199-6bdee3383b0b`
Grouped report: `Docs/researches/groups/group-002199-6bdee3383b0b_research.md`

## `sources/bpf-next/drivers/media/platform/qcom/venus/helpers.h`
- Purpose: exported helper API for Venus session/buffer/property operations.
- Important symbols: declarations spanning vb2 queue hooks, buffer requirement queries, frame-size helpers, property setters, DPB/internal buffer management, initial buffer processing, and metadata/profile helpers.
- Dependencies/integration: used by encoder/decoder instance code and possibly other Venus modules as the common “session utility” surface.
- Risks/study notes: the breadth of this header shows `helpers.c` is a major abstraction layer; when tracing behavior, group functions by lifecycle stage rather than reading alphabetically.
