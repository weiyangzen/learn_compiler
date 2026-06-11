# Research: sources/bcc/tools/old/statsnoop.py

Source group: `group-000081-4ea710fbd56b`
Grouped report: `Docs/researches/groups/group-000081-4ea710fbd56b_research.md`

## `sources/bcc/tools/old/statsnoop.py`
Purpose: traces `stat`-family syscalls and prints result/path. Important symbols: temp map `args_filename`, `trace_entry()`, `trace_return()`, and multi-probe attachment to `sys_stat`, `sys_statfs`, `sys_newstat`. Dependencies/integration: legacy syscall names and `trace_fields()` user parsing similar to `old/opensnoop.py`. Risks/study notes: grouping `statfs` with pathname-based stat output is a historical simplification; syscall coverage is incomplete on modern kernels and libc wrappers.
