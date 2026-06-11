# Research: sources/bcc/tools/execsnoop.py

Source group: `group-000079-ccdddd6e3371`
Grouped report: `Docs/researches/groups/group-000079-ccdddd6e3371_research.md`

## `sources/bcc/tools/execsnoop.py`
Purpose: trace `execve` syscalls, reconstruct argv, and optionally show failures, timestamps, UID, CPU, parent PID/command, regex filters, and container filters.
Important symbols/config: BPF emits separate `EVENT_ARG` and `EVENT_RET` records; argv strings are accumulated in Python `defaultdict(list)` per PID until return; `MAXARG`, UID/PPID filters, and `CPU_RUNNING_ON` access path are injected dynamically.
Dependencies/integration: attaches kprobe/kretprobe to the resolved `execve` syscall; uses `filter_by_containers(args)` and BTF/kernel checks for `task_struct.cpu`; fallback `get_ppid()` reads `/proc/<pid>/status`.
Risks/study notes: argv assembly is best-effort and keyed only by PID, so very short-lived/reused PIDs can confuse state; max-args truncates with literal `...`; only `execve`, not `execveat`, is traced here.
