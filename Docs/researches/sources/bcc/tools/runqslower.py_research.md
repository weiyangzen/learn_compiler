# Research: sources/bcc/tools/runqslower.py

Source group: `group-000081-4ea710fbd56b`
Grouped report: `Docs/researches/groups/group-000081-4ea710fbd56b_research.md`

## `sources/bcc/tools/runqslower.py`
Purpose: event tracer for long scheduler delays above a threshold, with optional previous-task context. Important symbols: array map `start` sized by `MAX_PID`, perf struct `data_t`, `trace_enqueue()`, raw tp / kprobe sched hooks, and compile-time filters `FILTER_US`, `FILTER_PID`, `FILTER_TGID`. Dependencies/integration: relies on `/proc/sys/kernel/pid_max` to size the array and `kernel_struct_has_field()` for task state selection; output comes through a perf buffer. Risks/study notes: array map cannot delete, so consumed timestamps are zeroed in place; this trades memory for speed but assumes PID upper bound is manageable; like `runqlat`, it combines wakeup latency and runnable-after-preemption latency.
