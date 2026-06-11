# Research: sources/bpf-next/kernel/user-return-notifier.c

Source group: `group-003953-088e9169ace1`
Grouped report: `Docs/researches/groups/group-003953-088e9169ace1_research.md`

## `sources/bpf-next/kernel/user-return-notifier.c`
- Purpose: per-CPU registration and firing of callbacks that run when returning to userspace.
- Important symbols: `user_return_notifier_register()`, `user_return_notifier_unregister()`, `fire_user_return_notifiers()`, and per-cpu `return_notifier_list`.
- Dependencies/config: relies on per-cpu hlist storage and `TIF_USER_RETURN_NOTIFY` thread flag management.
- Integration role: lets subsystems defer atomic-context work until the user-return boundary on the same CPU.
- Risks: unregister must happen from atomic context and same CPU as registration; misuse would corrupt the per-cpu list or thread flag state.
- Study notes: very small API surface; the important invariant is CPU locality.
