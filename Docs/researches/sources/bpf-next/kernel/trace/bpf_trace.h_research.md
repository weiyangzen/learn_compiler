# Research: sources/bpf-next/kernel/trace/bpf_trace.h

Source group: `group-003942-4dd85384ef03`
Grouped report: `Docs/researches/groups/group-003942-4dd85384ef03_research.md`

## `sources/bpf-next/kernel/trace/bpf_trace.h`
Purpose: declares the `bpf_trace_printk` trace event used by tracing-side BPF printk helpers.

Important symbols/configuration:
- `TRACE_SYSTEM bpf_trace` names the trace subsystem.
- `TRACE_EVENT(bpf_trace_printk, ...)` defines one argument/event field:
  - `TP_PROTO(const char *bpf_string)`
  - `__string(bpf_string, bpf_string)`
  - `TP_printk("%s", __get_str(bpf_string))`
- `TRACE_INCLUDE_PATH .` and `TRACE_INCLUDE_FILE bpf_trace` make `define_trace.h` generate the tracepoint implementation correctly from this local header.

Dependencies and integration role:
- Consumed by `bpf_trace.c` via `#define CREATE_TRACE_POINTS` and `#include "bpf_trace.h"`.
- Provides the tracepoint backend for `trace_bpf_trace_printk(...)`, which `bpf_trace_printk()` and `bpf_trace_vprintk()` emit to.

Risks:
- The ABI is intentionally tiny: one formatted string only. Any change to field layout/name affects trace tooling expectations.
- This event is part of a tracing path; excessive use from BPF programs can create heavy trace output.

Study notes:
- This is a standard kernel trace-event definition header: declaration-only here, codegen occurs through `trace/define_trace.h`.
- Useful to pair with the helper implementations in `bpf_trace.c` to see the full printk data path.
