# Research: sources/bpf-next/include/linux/cn_proc.h

Source group: `group-003749-32ab4c95c5e5`
Grouped report: `Docs/researches/groups/group-003749-32ab4c95c5e5_research.md`

## `sources/bpf-next/include/linux/cn_proc.h`
- Purpose: process-events connector API between task lifecycle hooks and the connector subsystem.
- Important symbols/configuration: exported hooks for fork, exec, id change, session id, ptrace, comm change, coredump, and exit; all stub to empty inline functions when `CONFIG_PROC_EVENTS` is disabled.
- Dependencies: imports UAPI event definitions from `<uapi/linux/cn_proc.h>` and assumes `struct task_struct`.
- Integration role: kernel task-management code can emit connector notifications without surrounding each call with Kconfig checks.
- Risks: disabled-config stubs silently drop all events; no return codes means producers cannot observe delivery issues.
- Study notes: this is a classic internal-notification fanout header: minimal API, all semantics defined by event consumers and the connector implementation.
