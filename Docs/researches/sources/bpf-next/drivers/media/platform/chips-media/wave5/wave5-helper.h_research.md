# Research: sources/bpf-next/drivers/media/platform/chips-media/wave5/wave5-helper.h

Source group: `group-002184-25787b159447`
Grouped report: `Docs/researches/groups/group-002184-25787b159447_research.md`

## `sources/bpf-next/drivers/media/platform/chips-media/wave5/wave5-helper.h`
- Purpose: declarations and small shared constants for the helper layer.
- Important symbols: `FMT_TYPES`, `MAX_FMTS`, plus prototypes for cleanup/release/queue init/event/format/buffer helpers.
- Dependencies: includes `wave5-vpu.h`, so it sits above the core device/instance type definitions.
- Integration role: common include for Wave5 decoder/encoder frontends that need the shared helper API.
- Risks: `MAX_FMTS` is a fixed compile-time table size; format iterators depend on unused slots being zeroed.
- Study notes: this header describes the reusable “frontend support” surface, not the low-level hardware ABI.
