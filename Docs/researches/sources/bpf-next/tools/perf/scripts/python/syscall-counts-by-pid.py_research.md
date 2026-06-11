# Research: sources/bpf-next/tools/perf/scripts/python/syscall-counts-by-pid.py

Source group: `group-004537-52e621a93d80`
Grouped report: `Docs/researches/groups/group-004537-52e621a93d80_research.md`

## `sources/bpf-next/tools/perf/scripts/python/syscall-counts-by-pid.py`
- Purpose: reports syscall totals grouped by `comm` and PID, with optional filtering by command name or numeric PID.
- Important symbols/config: `for_comm`, `for_pid`, and nested `autodict()` storage `syscalls[comm][pid][id]`.
- Dependencies/integration: handles both raw and synthesized syscall enter callbacks and uses `Util.syscall_name()` for display.
- Risks/study notes: initialization relies on catching `TypeError` from `autodict` leaf values; final iteration order for comm/PID groups is not explicitly sorted.
