# Research: sources/bpf-next/kernel/trace/trace_output.c

Source group: `group-003951-4572d2aff0f3`
Grouped report: `Docs/researches/groups/group-003951-4572d2aff0f3_research.md`

## `sources/bpf-next/kernel/trace/trace_output.c`
Purpose: provides generic trace event registration and a large set of formatting/output helpers for built-in tracing record types.

Important symbols/configuration: event registry guarded by `trace_event_sem` and `event_hash`; registration APIs `register_trace_event()`, `unregister_trace_event()`, `ftrace_find_event()`; formatting helpers like `trace_print_flags_seq()`, `trace_print_bitmask_seq()`, `trace_print_context()`, `trace_print_lat_context()`, `seq_print_ip_sym()`, and per-event printers for `TRACE_FN`, `TRACE_CTX`, `TRACE_WAKE`, `TRACE_STACK`, `TRACE_USER_STACK`, `TRACE_HWLAT`, `TRACE_OSNOISE`, `TRACE_TIMERLAT`, `TRACE_BPUTS`, `TRACE_BPRINT`, `TRACE_PRINT`, `TRACE_RAW_DATA`, and `TRACE_FUNC_REPEATS`.

Dependencies: tracing core structures from `trace.h`, `trace_output.h`, BTF helpers (`trace_btf.h`) for argument pretty-printing, scheduler/mm helpers for user-IP lookup, kallsyms, and the kernel IDA/hash APIs.

Integration role: this is the central output layer translating ring-buffer entries into human-readable, raw, hex, or binary forms and registering the built-in trace event types during `init_events()`.

Risks: field printers must trust `iter->ent_size` and dynamic string offsets; the code has explicit overflow checks and `<OVERFLOW>` fallbacks. User-space symbol resolution (`SYM_USEROBJ`) walks VMAs and can fail or expose only partial context. BTF-based function argument printing is best-effort and limited by available arg registers and type support.

Study notes: `print_fields()` is the generic decoder for trace event fields; `trace_print_lat_fmt()` and timestamp helpers define the standard latency-trace prefixes; event type numbers above `__TRACE_LAST_TYPE` are dynamically allocated through `trace_event_ida`.
