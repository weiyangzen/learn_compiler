# Research: sources/bpf-next/include/linux/user-return-notifier.h

Source group: `group-003822-29b0ceb23dad`
Grouped report: `Docs/researches/groups/group-003822-29b0ceb23dad_research.md`

## `sources/bpf-next/include/linux/user-return-notifier.h`
Purpose: per-task callback facility fired on return to userspace. Important symbols: `struct user_return_notifier`, register/unregister, `propagate_user_return_notify()`, `fire_user_return_notifiers()`, config stubs. Dependencies: sched/thread-flag APIs when enabled. Integration role: lets subsystems defer work until just before user return, with thread flag propagation across context switches. Risks: feature disappears into empty stubs when disabled; correct thread-flag management is essential to avoid lost notifications. Study notes: propagation helper explicitly transfers `TIF_USER_RETURN_NOTIFY` from prev to next task on switch.
