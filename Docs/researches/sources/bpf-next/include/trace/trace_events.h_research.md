# Research: sources/bpf-next/include/trace/trace_events.h

Source group: `group-003860-4d36496ba33d`
Grouped report: `Docs/researches/groups/group-003860-4d36496ba33d_research.md`

## `sources/bpf-next/include/trace/trace_events.h`
- Purpose: the main trace-event code-generation pipeline for standard kernel tracepoints.
- Important symbols/config: stages 1-7 are stitched together here; `TRACE_EVENT`, `DECLARE_EVENT_CLASS`, `DEFINE_EVENT`, syscall variants, perf hooks, raw output generation, field metadata, offset calculators, runtime reservation/commit callbacks, and final `trace_event_call` objects are all produced from one header inclusion model.
- Dependencies/integration: this is the core DSL implementation behind all `include/trace/events/*.h` files.
- Risks/study notes: many comments document the generated shapes precisely; understanding this file is essential for interpreting every trace header in the manifest.
