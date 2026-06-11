# Research: sources/bpf-next/kernel/latencytop.c

Source group: `group-003918-0971a66dd1ff`
Grouped report: `Docs/researches/groups/group-003918-0971a66dd1ff_research.md`

## `sources/bpf-next/kernel/latencytop.c`
Purpose: records scheduler sleep latency causes for the LatencyTop userspace tool, both globally and per task, keyed by captured backtraces.

Important symbols/configuration:
- Global store: `latency_record[MAXLR]`, raw spinlock `latency_lock`, `latencytop_enabled`.
- Sysctl under `CONFIG_SYSCTL`: `kernel/latencytop`, which also forces schedstat on.
- Recording: `__account_scheduler_latency()`, helper `account_global_scheduler_latency()`.
- Reset helpers: `clear_tsk_latency_tracing()`, `clear_global_latency_tracing()`.
- Procfs export: `/proc/latency_stats` via `lstats_*` ops.

Dependencies:
- Uses stack trace capture `stack_trace_save_tsk()`, task-local latency arrays, procfs, seq_file, schedstat.

Integration role:
- Lightweight observability feature for sleep-induced latency attribution.

Risks:
- Fixed-size record arrays (`MAXLR`, `LT_SAVECOUNT`) silently stop tracking new causes when full.
- Global lock covers both global and per-task updates.
- Long interruptible waits (>5ms) are intentionally ignored, which shapes interpretation.

Study notes:
- Matching is by raw backtrace array equality, not symbolic text; `%ps` formatting is only for export.
