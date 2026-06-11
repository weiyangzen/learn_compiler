# Research: sources/bpf-next/lib/trace_readwrite.c

Source group: `group-003987-0417c2c8ad09`
Grouped report: `Docs/researches/groups/group-003987-0417c2c8ad09_research.md`

## `sources/bpf-next/lib/trace_readwrite.c`
Purpose: defines and exports MMIO read/write tracepoint logging shims. When enabled, drivers or helpers can call `log_*_mmio()` to emit rwmmio trace events.

Important symbols/config: code exists only under `CONFIG_TRACE_MMIO_ACCESS`; exported functions are `log_write_mmio`, `log_post_write_mmio`, `log_read_mmio`, and `log_post_read_mmio`. `CREATE_TRACE_POINTS` plus `<trace/events/rwmmio.h>` instantiates the tracepoints.

Dependencies/integration: integrates tracing, ftrace-style tracepoints, and MMIO instrumentation call sites. It exports both function symbols and tracepoint symbols for consumers/modules.

Risks/study notes: no behavior exists when the config is off, so callers must be compiled accordingly. This file is intentionally thin; most semantics live in the trace event definition and the instrumentation sites elsewhere.
