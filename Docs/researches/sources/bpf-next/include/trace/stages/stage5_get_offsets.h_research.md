# Research: sources/bpf-next/include/trace/stages/stage5_get_offsets.h

Source group: `group-003860-4d36496ba33d`
Grouped report: `Docs/researches/groups/group-003860-4d36496ba33d_research.md`

## `sources/bpf-next/include/trace/stages/stage5_get_offsets.h`
- Purpose: stage 5 computes per-event dynamic-data sizes and offsets.
- Important symbols/config: `__dynamic_array`/`__rel_dynamic_array` update `__data_size` and encode offset+length into 32-bit loc fields; `__string_src()` normalizes null strings to `EVENT_NULL_STR`; fixed fields are compile-time checked against accidental array syntax.
- Dependencies/integration: used in generated `trace_event_get_offsets_*` helpers before buffer reservation.
- Risks/study notes: length is stored in the upper 16 bits, so dynamic field sizes are bounded by that encoding; the fake `struct _test_no_array_*` trick is a deliberate API misuse detector.
