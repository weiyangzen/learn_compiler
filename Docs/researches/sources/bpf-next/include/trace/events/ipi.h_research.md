# Research: sources/bpf-next/include/trace/events/ipi.h

Source group: `group-003857-88679f10e845`
Grouped report: `Docs/researches/groups/group-003857-88679f10e845_research.md`

## `sources/bpf-next/include/trace/events/ipi.h`
- Purpose: traces IPI sends to a CPU or mask, and optionally higher-level raise/entry/exit reason strings when `CONFIG_HAVE_EXTRA_IPI_TRACEPOINTS` is enabled.
- Important symbols: `ipi_send_cpu`, `ipi_send_cpumask`, optional `ipi_raise`, and shared `ipi_handler` class reused by `ipi_entry`/`ipi_exit`.
- Dependencies/integration: uses cpumask trace helpers and symbolized callsite/callback pointers. Risk/study note: reason strings must be static `__tracepoint_string` objects; otherwise lifetime safety is on the caller.
