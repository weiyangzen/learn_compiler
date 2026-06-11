# Research: sources/bpf-next/tools/perf/scripts/python/futex-contention.py

Source group: `group-004536-a0b7198185a4`
Grouped report: `Docs/researches/groups/group-004536-a0b7198185a4_research.md`

## `sources/bpf-next/tools/perf/scripts/python/futex-contention.py`
- Purpose: measure elapsed wait time for `FUTEX_WAIT` operations and summarize contention by `(tid, lock-address)`.
- Important symbols/config: `thread_thislock` and `thread_blocktime` track in-flight waits; `lock_waits` stores accumulated stats via `add_stats`; hooks are `syscalls__sys_enter_futex`, `syscalls__sys_exit_futex`, `trace_begin`, `trace_end`.
- Dependencies: perf trace util `Util` for `FUTEX_CMD_MASK`, `FUTEX_WAIT`, `nsecs`, and `add_stats`.
- Integration role: on futex entry it records wait start time and lock address; on exit it computes elapsed time and folds it into long-lived per-lock stats, then prints min/max/avg/count at end.
- Risks: in-flight state is keyed only by TID, so overlapping/nested futex waits on one thread would overwrite prior state. There is no explicit handling for missing enter/exit pairing beyond membership checks.
- Study notes: this is a direct translation of a SystemTap-style contention probe into perf Python hooks. The output is intentionally aggregated rather than event-by-event.
