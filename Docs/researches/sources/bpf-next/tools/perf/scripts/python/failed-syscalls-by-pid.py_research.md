# Research: sources/bpf-next/tools/perf/scripts/python/failed-syscalls-by-pid.py

Source group: `group-004536-a0b7198185a4`
Grouped report: `Docs/researches/groups/group-004536-a0b7198185a4_research.md`

## `sources/bpf-next/tools/perf/scripts/python/failed-syscalls-by-pid.py`
- Purpose: perf trace script that counts failing syscalls, grouped by `comm`, `pid`, syscall ID, and error return code.
- Important symbols/config: optional single CLI filter interpreted as either PID or command name; `syscalls = autodict()` stores nested counters; hooks are `trace_begin`, `trace_end`, `raw_syscalls__sys_exit`, and compatibility wrapper `syscalls__sys_exit`.
- Dependencies: perf trace utility modules from `PERF_EXEC_PATH`, notably `autodict`, `syscall_name`, and `strerror`.
- Integration role: attaches to syscall-exit events and records only negative `ret` values, then prints a hierarchical summary at trace end.
- Risks: output ordering is only sorted at the errno/count leaf level; command/PID/syscall group order depends on dict iteration. The usage string names a different script (`syscall-counts-by-pid.py`), which is misleading.
- Study notes: the `raw_...` and non-raw hook pair is a compatibility pattern for different perf event naming paths. Counter initialization relies on `autodict()` plus catching `TypeError` on first write.
