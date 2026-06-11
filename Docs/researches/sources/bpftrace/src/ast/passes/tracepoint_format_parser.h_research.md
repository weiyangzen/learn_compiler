# Research: sources/bpftrace/src/ast/passes/tracepoint_format_parser.h

Source group: `group-004690-680ff4a1a9ba`
Grouped report: `Docs/researches/groups/group-004690-680ff4a1a9ba_research.md`

## `sources/bpftrace/src/ast/passes/tracepoint_format_parser.h`
- Purpose: declares tracepoint format parsing API and error type.
- Important symbols: `TracepointFormatFileError`, `TracepointFormatParser`.
- Integration role: reusable helper for argument/type resolution of tracepoint probes.
- Study note: parser exposes a protected stream-based `get_tracepoint_struct()` for tests/subclassing.
