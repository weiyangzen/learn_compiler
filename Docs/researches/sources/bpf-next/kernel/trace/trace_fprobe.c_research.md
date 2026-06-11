# Research: sources/bpf-next/kernel/trace/trace_fprobe.c

Source group: `group-003950-7822989371c9`
Grouped report: `Docs/researches/groups/group-003950-7822989371c9_research.md`

## `sources/bpf-next/kernel/trace/trace_fprobe.c`
Purpose: dynamic event backend for fprobe-based tracing, supporting function-entry probes, function-exit probes, and tracepoint-backed probes exposed through the generic dyn_event/trace_probe interfaces.

- Important symbols: `struct trace_fprobe` wrapping `struct fprobe` plus `struct trace_probe`; dyn_event ops `trace_fprobe_ops`; registration pipeline `trace_fprobe_create_internal()` -> `alloc_trace_fprobe()` -> `register_trace_fprobe_event()`; runtime dispatchers `fentry_dispatcher()` / `fexit_dispatcher()`; tracepoint-specific tracking via `struct tracepoint_user`.
- Configuration/ABI details: command syntax accepts `f...` for function probes and `t...` for tracepoint probes; `%return` or `$retval` selects exit probes; group defaults are `FPROBE_EVENT_SYSTEM` or `TRACEPOINT_EVENT_SYSTEM`; return probes can carry entry-side saved data through `entry_data`.
- Dependencies: fprobe core, trace_probe helpers/templates, dyn_events, tracing event registration, optional perf event submission, module/tracepoint notifier infrastructure, kallsyms, and security lockdown (`LOCKDOWN_KPROBES`).
- Integration role: this is the glue between textual probe definitions and live fprobe registrations. It reuses generic trace_probe argument parsing/printing but supplies fprobe-specific fetch semantics and attach/detach logic, including late module/tracepoint appearance handling.
- Risks: target availability is dynamic. Tracepoint probes may exist before the target tracepoint or module is loaded, so notifier paths must re-register correctly; function probes can verify successfully and still fail later without a held module ref. Event sharing is subtle: multiple probe sites can append to one event only if return/tracepoint mode and argument types match.
- Study notes: understand three layers separately: parse/define (`trace_probe_*` helpers), event registration (`trace_probe_register_event_call()`), and live attach (`register_fprobe*`, tracepoint-user bookkeeping). `process_fetch_insn()` is the fprobe-specific fetch interpreter entry point.
