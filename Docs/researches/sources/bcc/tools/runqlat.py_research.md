# Research: sources/bcc/tools/runqlat.py

Source group: `group-000081-4ea710fbd56b`
Grouped report: `Docs/researches/groups/group-000081-4ea710fbd56b_research.md`

## `sources/bcc/tools/runqlat.py`
Purpose: histograms scheduler run-queue latency, with optional per-PID/TID/PID-namespace breakdown and raw-tracepoint preference. Important symbols: `start` hash, dynamic histogram `STORAGE`, helper `trace_enqueue()`, raw tp or kprobe sched hooks, `pid_namespace()` helper handling old/new task PID storage layouts, and unit conversion via `FACTOR`. Dependencies/integration: uses `support_raw_tracepoint()`, `kernel_struct_has_field()` for task state, and runtime constants from `/proc/sys/kernel/pid_max` and `/proc/sys/user/max_pid_namespaces`. Risks/study notes: two latency sources are intentionally merged: wakeup-to-run and involuntary context-switch runnable delay; PID namespace extraction is brittle but carefully version-guarded; `pid` CLI actually filters TGID from kernel perspective.
