# Research: sources/bcc/tools/old/oomkill.py

Source group: `group-000081-4ea710fbd56b`
Grouped report: `Docs/researches/groups/group-000081-4ea710fbd56b_research.md`

## `sources/bcc/tools/old/oomkill.py`
Purpose: legacy OOM killer tracer that emits trigger/target PIDs, comms, pages, and current `/proc/loadavg`. Important symbols: perf struct `data_t`, kprobe `oom_kill_process`, ctypes mirror `Data`, and `print_event()`. Dependencies/integration: hooks older `oom_kill_process` signature taking `task_struct *p` and reads load average in user space for context. Risks/study notes: probe signature differs from the modern tool; no stack trace capture; uses direct `bpf_probe_read` on `p->comm`, reflecting older helper style.
