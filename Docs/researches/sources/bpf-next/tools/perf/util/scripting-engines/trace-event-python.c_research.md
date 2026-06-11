# Research: sources/bpf-next/tools/perf/util/scripting-engines/trace-event-python.c

Source group: `group-004560-a6750f57bfd8`
Grouped report: `Docs/researches/groups/group-004560-a6750f57bfd8_research.md`

## `sources/bpf-next/tools/perf/util/scripting-engines/trace-event-python.c`
- Purpose: implements perf’s embedded Python scripting engine, translating `perf_sample`, tracepoint payloads, stats, throttle/switch events, and optional database-export rows into Python callbacks.
- Important symbols/config: `struct tables` caches Python handlers plus `db_export` state; `python_scripting_ops` is the integration entrypoint; `HAVE_LIBTRACEEVENT` gates tracepoint decoding/script generation; `perf_db_export_mode`, `perf_db_export_calls`, and `perf_db_export_callchains` are Python-side switches read from `__main__`.
- Dependencies: heavy use of Python C API, perf internals (`evsel`, `thread`, `machine`, `callchain`, `db-export`, `mem-info`, `perf_regs`), and libtraceevent for tracepoint field parsing/symbolic flag expansion.
- Integration role: bridges perf’s `scripting_ops` callbacks into Python handlers such as `trace_begin`, `trace_end`, per-tracepoint `system__event`, `process_event`, `context_switch`, `auxtrace_error`, and DB table handlers like `sample_table`.
- Risks: most failures are fatal (`Py_FatalError` / `handler_call_die`), so script bugs abort the whole process; `MAX_FIELDS` is a fixed tuple preallocation bound for dynamic handler arguments; `set_regs_in_dict()` sizes its buffer from `sample_regs_intr` and may under-size when only user regs are larger; tracepoint symbol-definition dedupe appears ineffective because `events_defined` is reset per event call.
- Study notes: `get_perf_sample_dict()` is the main schema for Python-visible sample metadata; `python_process_tracepoint()` shows the split between explicit event-field arguments and fallback dict delivery; DB export is not separate codegen, it reuses normal event flow via `db_export__sample()` and table callbacks.
