# Research: sources/babeltrace/src/bindings/python/bt2/bt2/trace.py

Source group: `group-000009-33f79294dccc`
Grouped report: `Docs/researches/groups/group-000009-33f79294dccc_research.md`

## `sources/babeltrace/src/bindings/python/bt2/bt2/trace.py`
- Purpose: Python wrappers for traces and mutable trace environments, plus destruction listener support and stream creation.
- Important symbols: `_TraceEnvironmentConst` / `_TraceEnvironment`, `_TraceConst`, `_Trace`, and `_trace_destruction_listener_from_native()`.
- Dependencies/integration: uses `stream`, `trace_class`, `user_attributes`, native destruction-listener bridge, and MIP checks for `namespace`/`uid` versus MIP-0 `uuid`.
- Risks/study notes: `environment` is mapping-like but deletion is unsupported; stream creation enforces automatic/manual stream ID policy before calling native constructors.
