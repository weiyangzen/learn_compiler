# Research: sources/bpf-next/tools/perf/util/data-convert-bt.c

Source group: `group-004549-20d1e98525b2`
Grouped report: `Docs/researches/groups/group-004549-20d1e98525b2_research.md`

## `sources/bpf-next/tools/perf/util/data-convert-bt.c`
- Purpose: converts `perf.data` into CTF traces using Babeltrace writer APIs.
- Important symbols/config:
  - `struct ctf_writer` owns the Babeltrace writer, stream class/clock, per-CPU streams, and cached field types.
  - `struct convert` embeds `perf_tool` callbacks plus conversion stats and optional time-range filtering.
  - `bt_convert__perf2ctf()` is the top-level flow: open session, configure writer/env/streams, process events, flush streams.
  - `add_generic_types()/add_generic_values()` map perf sample fields into CTF payloads.
  - `add_tracepoint_types()/add_tracepoint_values()` mirror libtraceevent tracepoint schemas and payload decoding.
  - `add_bpf_output_*` and `add_callchain_output_values()` emit special raw/BPF and callchain payloads.
- Dependencies:
  - Babeltrace CTF writer/IR APIs are central.
  - Optional libtraceevent support for tracepoint format introspection.
  - perf session/event machinery and time-range parsing.
- Integration role: one of perf’s export backends; it replays perf events through a `perf_tool` and serializes them into a CTF stream model, with one stream per CPU.
- Risks:
  - Many Babeltrace object lifetimes are manual; error paths can leak or double-put if changed carelessly.
  - `get_sample_cpu()` bounds check uses `cpu > cw->stream_cnt`, which is suspicious because equal-to-count would also be out of range.
  - Non-sample export is only partially modeled and pinned to CPU 0, which may not match user expectations.
  - Tracepoint field-name sanitization/deduplication is necessary because CTF identifiers are stricter than kernel trace field names.
- Study notes:
  - The conversion is schema-first: event classes are built before samples are emitted.
  - Pipe mode handling is notable: event descriptions/features may arrive later, so setup is staged across `process_feature_event()` and `process_tracing_data()`.
