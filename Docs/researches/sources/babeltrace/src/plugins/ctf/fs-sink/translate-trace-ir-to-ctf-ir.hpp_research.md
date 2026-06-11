# Research: sources/babeltrace/src/plugins/ctf/fs-sink/translate-trace-ir-to-ctf-ir.hpp

Source group: `group-000033-385d88550f3e`
Grouped report: `Docs/researches/groups/group-000033-385d88550f3e_research.md`

## `sources/babeltrace/src/plugins/ctf/fs-sink/translate-trace-ir-to-ctf-ir.hpp`
- Purpose: declares translation entry points from trace IR to the sink’s internal CTF IR for traces, stream classes, and event classes.
- Important symbols: `try_translate_event_class_trace_ir_to_ctf_ir()`, `try_translate_stream_class_trace_ir_to_ctf_ir()`, `translate_trace_trace_ir_to_ctf_ir()`.
- Dependencies: Babeltrace forward types plus external definitions of `fs_sink_comp`, `fs_sink_ctf_stream_class`, and `fs_sink_ctf_trace`.
- Integration role: this is the public internal API consumed by `fs-sink.cpp`, `fs-sink-stream.cpp`, and `fs-sink-trace.cpp`.
- Risks: similar to the other translator headers, it relies on incomplete types being known transitively; practical but loosely coupled.
- Study notes: the `try_translate_*` naming reflects cache-aware lookup semantics, not just pure translation.
