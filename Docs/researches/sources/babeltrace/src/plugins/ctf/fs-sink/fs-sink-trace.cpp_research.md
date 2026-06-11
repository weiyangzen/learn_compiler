# Research: sources/babeltrace/src/plugins/ctf/fs-sink/fs-sink-trace.cpp

Source group: `group-000033-385d88550f3e`
Grouped report: `Docs/researches/groups/group-000033-385d88550f3e_research.md`

## `sources/babeltrace/src/plugins/ctf/fs-sink/fs-sink-trace.cpp`
- Purpose: manages per-trace output directories, LTTng-style path derivation, metadata file emission, and destruction listener wiring.
- Important symbols: `fs_sink_will_create_lttng_index()`, `sanitize_trace_path()`, `make_lttng_trace_path_rel()`, `make_trace_path()`, `fs_sink_trace_create()`, `fs_sink_trace_destroy()`, and the `ir_trace_destruction_listener()`.
- Dependencies: GLib filesystem helpers (`g_mkdir*`, `g_file_test`), Babeltrace trace/environment APIs, the CTF IR translators, and metadata emitters for TSDL/JSON.
- Integration role: bridges component-level configuration (`fs_sink_comp`) with per-trace materialization. It creates output directories early and writes `metadata` only on trace destruction/final teardown.
- Risks: path derivation is strict about LTTng environment keys and version checks; any mismatch silently falls back to simpler naming. Metadata is written during destruction and aborts fatally on open/write failures, so cleanup is not best-effort here.
- Study notes: `assume_single_trace` bypasses all relative-path logic and uses the configured output directory directly. LTTng index creation is decoupled from CTF version and driven by explicit mode or tracer-name heuristics.
