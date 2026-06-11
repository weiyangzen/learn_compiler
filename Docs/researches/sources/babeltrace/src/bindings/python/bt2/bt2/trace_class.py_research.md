# Research: sources/babeltrace/src/bindings/python/bt2/bt2/trace_class.py

Source group: `group-000009-33f79294dccc`
Grouped report: `Docs/researches/groups/group-000009-33f79294dccc_research.md`

## `sources/babeltrace/src/bindings/python/bt2/bt2/trace_class.py`
- Purpose: large mutable API for creating traces, stream classes, field locations, and many field-class variants from a trace class.
- Important symbols: `_TraceClassConst` exposes mapping semantics over stream classes, graph MIP version, automatic stream-class ID mode, and destruction listeners. `_TraceClass` adds `__call__()` to instantiate traces, `create_stream_class()`, `create_field_location()`, `_check_and_wrap_field_class()`, and a long family of `create_*_field_class()` methods.
- Dependencies/integration: central constructor layer for `field_class`, `stream_class`, `clock_class`, `field_location`, and integer range sets; the exposed API is heavily MIP-sensitive and often routes to different native constructors for MIP 0 vs MIP >= 1.
- Risks/study notes: this file contains substantial compatibility logic and deprecation shims. The main study axis is how MIP changes representation rules for dynamic arrays, options, variants, blobs, UUID/UID-like metadata, and selector/length references.
