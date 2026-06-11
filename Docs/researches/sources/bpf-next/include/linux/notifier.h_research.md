# Research: sources/bpf-next/include/linux/notifier.h

Source group: `group-003793-afbbbfa5b306`
Grouped report: `Docs/researches/groups/group-003793-afbbbfa5b306_research.md`

## `sources/bpf-next/include/linux/notifier.h`
- Purpose: declares the kernel notifier-chain API for event fanout without hard-coded callback lists; supports atomic, blocking, raw, and SRCU variants with different execution/locking constraints.
- Important symbols/config: `struct notifier_block`, `notifier_fn_t`, head types (`atomic_notifier_head`, `blocking_notifier_head`, `raw_notifier_head`, `srcu_notifier_head`), init macros, register/unregister/call-chain entrypoints, and return/status macros like `NOTIFY_OK`, `NOTIFY_STOP`, `notifier_from_errno()`, `notifier_to_errno()`.
- Dependencies/integration: depends on locking/RCU primitives (`spinlock`, `rwsem`, `mutex`, `srcu`); this is a cross-subsystem contract used by modules and core kernel code to publish lifecycle/state changes.
- Risks/study notes: callback context rules are critical; unregistering from inside active chains is forbidden for most types; SRCU heads require dynamic cleanup; priority ordering and stop-mask semantics matter for veto-style users.
