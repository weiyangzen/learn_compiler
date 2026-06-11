# Research: sources/bpf-next/ipc/msg.c

Source group: `group-003896-9f1625317c33`
Grouped report: `Docs/researches/groups/group-003896-9f1625317c33_research.md`

## `sources/bpf-next/ipc/msg.c`
- Purpose: SysV message queue implementation for `msgget/msgsnd/msgrcv/msgctl`, including namespace accounting, compat paths, and `/proc/sysvipc/msg`.
- Important symbols/config: `msg_queue`, `msg_receiver`, `msg_sender`, `MSG_BARRIER` notes, search modes (`SEARCH_*`), `newque`, `freeque`, `do_msgsnd`, `do_msgrcv`, `msgctl_*`, and namespace counters `percpu_msg_bytes`/`percpu_msg_hdrs`.
- Dependencies: generic IPC ID management from `util.h`, security hooks, RCU, wake_q, compat helpers from `compat.c`, and payload helpers from `msgutil.c`.
- Integration role: one of the three core SysV IPC object implementations; exports init/exit hooks for namespace setup and procfs introspection.
- Risks: lockless receive path depends on precise ordering between `r_msg` stores and wakeups; sender/receiver wait queues plus RCU object lifetime make RMID races central; `MSG_COPY` handling introduces a distinct non-destructive ABI path.
- Study notes: the queue storage itself is just a list of `msg_msg`; most complexity is in waiting semantics, permission checks, and versioned `msgctl` marshalling.
