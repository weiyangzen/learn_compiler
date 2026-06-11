# Research: sources/bpf-next/kernel/trace/trace_pid.c

Source group: `group-003951-4572d2aff0f3`
Grouped report: `Docs/researches/groups/group-003951-4572d2aff0f3_research.md`

## `sources/bpf-next/kernel/trace/trace_pid.c`
Purpose: implements PID filter helpers and seq/write support for tracing PID lists.

Important symbols/configuration: `trace_find_filtered_pid()`, `trace_ignore_this_task()`, `trace_filter_add_remove_task()`, seq helpers `trace_pid_start()/next()/show()`, and `trace_pid_write()`.

Dependencies: `trace.h` abstractions for `trace_pid_list`, parser helpers, and kernel PID/task types.

Integration role: used by tracing subsystems that maintain allow/deny PID filters, including propagation on fork and cleanup on exit, plus user-facing seq_file and write parsing support.

Risks: `trace_pid_write()` always rebuilds a new list for atomicity, but partial parse failure discards the whole update. Semantics of `filtered_pids` versus `filtered_no_pids` are asymmetric and easy to misread: allow-list absence means “trace all,” deny-list presence vetoes matching tasks.

Study notes: seq iteration encodes PID `0` by returning `pid + 1` so `NULL` can still terminate iteration; write input is newline/token based and clears the list when no PIDs are provided.
