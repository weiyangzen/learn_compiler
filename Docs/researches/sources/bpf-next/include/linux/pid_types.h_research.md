# Research: sources/bpf-next/include/linux/pid_types.h

Source group: `group-003798-74f91a17cb5f`
Grouped report: `Docs/researches/groups/group-003798-74f91a17cb5f_research.md`

## `sources/bpf-next/include/linux/pid_types.h`
- Purpose: minimal shared PID type definitions.
- Important symbols/config: `enum pid_type` (`PIDTYPE_PID`, `TGID`, `PGID`, `SID`, `MAX`) and declaration of `init_pid_ns`.
- Dependencies/integration: used by PID core, task helpers, and any code needing stable classification of PID attachment kinds.
- Risks/study notes: tiny header, but enum ordering matters because arrays like `pid->tasks[PIDTYPE_MAX]` depend on it.
