# Research: sources/bpf-next/include/trace/stages/stage4_event_fields.h

Source group: `group-003860-4d36496ba33d`
Grouped report: `Docs/researches/groups/group-003860-4d36496ba33d_research.md`

## `sources/bpf-next/include/trace/stages/stage4_event_fields.h`
- Purpose: stage 4 emits `trace_event_fields` descriptors for format metadata and filtering.
- Important symbols/config: field macros expand to initializer records with type/name/size/alignment/sign/filter-type; dynamic and relative arrays are exposed as `__data_loc` / `__rel_loc` pseudo-fields.
- Dependencies/integration: drives `/sys/kernel/tracing/events/.../format` content and filter parser behavior.
- Risks/study notes: `is_signed_type()` decisions become part of filter semantics, so type choices in trace headers matter beyond printing.
