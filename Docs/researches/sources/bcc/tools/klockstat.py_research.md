# Research: sources/bcc/tools/klockstat.py

Source group: `group-000080-ef043ae8fb10`
Grouped report: `Docs/researches/groups/group-000080-ef043ae8fb10_research.md`

## `sources/bcc/tools/klockstat.py`
- Purpose: lock contention/hold-time profiler for `mutex_lock`/`mutex_unlock`, grouped by kernel stack and split into acquisition and hold statistics.
- Important symbols/config: multiple BPF maps hold per-thread depth, acquisition timestamps, hold timestamps, stack IDs, and aggregated count/max/total reports; `enabled` gate lets the userspace loop sample only during requested intervals.
- Dependencies/integration: prefers `KFUNC_PROBE`/`KRETFUNC_PROBE` when supported, otherwise falls back to kprobes; uses `BPF_STACK_TRACE` with configurable `--stack-storage-size`; postprocessing can use hash-table batch ops.
- Risks/study notes: filtering by `caller` appears suspect because `caller.find(...)` treats match-at-offset-0 as false; nested lock tracking is depth-based rather than lock-address-based, so it profiles call sites rather than individual lock instances.
