# Research: sources/bcc/tools/old/opensnoop.py

Source group: `group-000081-4ea710fbd56b`
Grouped report: `Docs/researches/groups/group-000081-4ea710fbd56b_research.md`

## `sources/bcc/tools/old/opensnoop.py`
Purpose: minimal `open(2)` tracer showing FD/error and path. Important symbols: temporary hash `args_filename`, `kprobe__sys_open`, `kretprobe__sys_open`, and user-space split of negative returns into errno. Dependencies/integration: legacy syscall-symbol tracing and `bpf_trace_printk` pipeline. Risks/study notes: only traces `sys_open`, missing `openat*`; filename pointer is stored across entry/return and dereferenced later, which works as a sample but is less robust than copying at entry.
