# Research: sources/bpf-next/tools/perf/scripts/python/sctop.py

Source group: `group-004537-52e621a93d80`
Grouped report: `Docs/researches/groups/group-004537-52e621a93d80_research.md`

## `sources/bpf-next/tools/perf/scripts/python/sctop.py`
- Purpose: periodically prints live syscall frequency totals, optionally filtered by command name and refresh interval.
- Important symbols/config: command-line parsing fills `for_comm` and `interval`; `syscalls = autodict()` stores counts; `print_syscall_totals()` clears counts after each refresh.
- Dependencies/integration: perf syscall enter callbacks (`raw_syscalls__sys_enter`, `syscalls__sys_enter`), `thread.start_new_thread()` for the periodic printer, and `Util.syscall_name()` / `clear_term()`.
- Risks/study notes: counter updates and periodic reads happen on different threads without synchronization; output is lossy by design because counts are reset every interval.
