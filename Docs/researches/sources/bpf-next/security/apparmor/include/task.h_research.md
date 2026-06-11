# Research: sources/bpf-next/security/apparmor/include/task.h

Source group: `group-004192-4b5023ca03d6`
Grouped report: `Docs/researches/groups/group-004192-4b5023ca03d6_research.md`

## `sources/bpf-next/security/apparmor/include/task.h`
Purpose: task-context storage and task-related mediation declarations.

Important symbols/configuration: `struct aa_task_ctx` stores `nnp`, `onexec`, `previous`, and `token`; helper APIs manage current-label replacement and hat/onexec transitions; ptrace/signal/userns permission constants live here.

Dependencies/integration: domain transitions, no-new-privs tracking, ptrace checks, and task security blobs all depend on this header.

Risks: transition state in `aa_task_ctx` must be cleared or duplicated correctly across exec/fork; token mismatches can trigger kill behavior higher up.

Study notes: `aa_clear_task_ctx_trans()` explains the lifecycle of deferred transition state.
