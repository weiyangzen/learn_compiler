# Research: sources/bcc/tools/cpuunclaimed.py

Source group: `group-000079-ccdddd6e3371`
Grouped report: `Docs/researches/groups/group-000079-ccdddd6e3371_research.md`

## `sources/bcc/tools/cpuunclaimed.py`
Purpose: sample run-queue lengths via perf events to estimate system-wide “unclaimed idle CPU,” plus verbose CSV/debug modes.
Important symbols/config: BPF perf-event handler reads `task->se.cfs_rq->nr_running` using a partial `cfs_rq` layout with conditional `runnable_weight`; user space groups per-CPU samples by timestamp proximity and derives running/idle/queued counts.
Dependencies/integration: relies on `PerfType.SOFTWARE/TASK_CLOCK`, multiprocessing CPU count, and optional compile-time probe `check_runnable_weight_field()` to adapt to kernel layout shifts.
Risks/study notes: heavily assumption-driven: synchronized sample offsets, all CPUs online, stable `cfs_rq` layout; exits if sample skew exceeds threshold because conclusions become unreliable; grouping/estimation is entirely in Python, not kernel-side.
