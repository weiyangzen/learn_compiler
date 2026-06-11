# Research: sources/bcc/tools/offcputime.py

Source group: `group-000081-4ea710fbd56b`
Grouped report: `Docs/researches/groups/group-000081-4ea710fbd56b_research.md`

## `sources/bcc/tools/offcputime.py`
Purpose: modern off-CPU profiler that aggregates blocked time by user/kernel stack, with PID/TID/thread-state filters and folded or multiline output. Important symbols: `positive_*` validators, `stack_id_err()`, eBPF maps `counts`, `start`, `stack_traces`, perf channel `warn_events`, and the `oncpu()` kprobe on `finish_task_switch*`. Dependencies/integration: Python `bcc.BPF`, `errno`, `signal`; dynamically patches `STATE_FIELD`, stack collection mode, and thresholds into the C source before loading. Risks/study notes: string-substitution-generated BPF must stay consistent with kernel field names and probe signatures; negative-duration warning path documents clock/order anomalies; lost stacks are surfaced with `ENOMEM` guidance via `--stack-storage-size`.
