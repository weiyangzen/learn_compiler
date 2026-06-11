# Research: sources/bpf-next/kernel/trace/trace_probe.c

Source group: `group-003952-9395ffe07c9f`
Grouped report: `Docs/researches/groups/group-003952-9395ffe07c9f_research.md`

## `sources/bpf-next/kernel/trace/trace_probe.c`
Purpose: shared implementation for probe-based dynamic trace events. It parses user probe arguments into `fetch_insn` programs, resolves BTF-backed argument types, manages probe-event metadata, builds print formats, and links probes to trace event calls.

Important symbols/configuration: `probe_fetch_types[]` defines supported scalar/string/symbol fetch types; `trace_probe_log_*()` and `trace_probe_err_text[]` centralize parser diagnostics under `dyn_event_ops_mutex`; `traceprobe_parse_probe_arg()` and `traceprobe_expand_meta_args()` are the main command parsers; `CONFIG_PROBE_EVENTS_BTF_ARGS` gates BTF-based argument/field parsing (`query_btf_context()`, `parse_btf_arg()`, `parse_btf_field()`); `CONFIG_HAVE_FUNCTION_ARG_ACCESS_API` gates return-probe entry argument capture via `probe_entry_arg` and `store_trace_entry_data()`.

Dependencies/integration: relies on `trace_probe.h` data structures and error codes, `trace_btf.h`, tracing core helpers such as `trace_define_field()`, `register_trace_event()`, event/file lists, ring-buffer print formatting, and kallsyms for late symbol resolution in `traceprobe_update_arg()`. It is the parser/backend used by kprobe/uprobe/eprobe/fprobe style frontends.

Risks: parser state is intricate and highly offset-sensitive; many paths mutate input strings in place; BTF field walking mixes pointer/dot semantics and bitfield tracking, so off-by-one or missing `FETCH_OP_END` handling would be subtle. Entry-arg caching for return probes assumes a strict `[ARG, ST_EDATA]` sequence layout. Symbol resolution is deferred, so stale/unresolvable symbols fail later.

Study notes: the core pipeline is `parse_probe_arg_type()` -> `parse_probe_arg()` -> BTF/type adjustments -> `finalize_fetch_insn()`. Read this together with `trace_probe_tmpl.h`, which executes the generated instruction streams.
