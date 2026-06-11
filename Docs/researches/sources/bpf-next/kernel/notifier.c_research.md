# Research: sources/bpf-next/kernel/notifier.c

Source group: `group-003923-4f790ff763ce`
Grouped report: `Docs/researches/groups/group-003923-4f790ff763ce_research.md`

## `sources/bpf-next/kernel/notifier.c`
- Purpose: core implementation of Linux notifier chains, with common list manipulation plus typed frontends for atomic, blocking, raw, and SRCU notifier heads.
- Important symbols: `notifier_chain_register()`, `notifier_chain_unregister()`, `notifier_call_chain()`, `notifier_call_chain_robust()`, exported `*_notifier_chain_*` APIs, and the built-in `die_chain` used by `notify_die()`.
- Configuration and instrumentation: `CONFIG_DEBUG_NOTIFIERS` validates callback text addresses; `CREATE_TRACE_POINTS` plus `trace_notifier_*` hooks record register/unregister/run events; `NOKPROBE_SYMBOL` blocks kprobe recursion on call sites.
- Dependencies: RCU primitives guard lockless readers; each chain type layers its own synchronization (`spin_lock_irqsave`, `rwsem`, caller-managed raw locking, `mutex` + SRCU).
- Integration role: this is shared kernel infrastructure for subsystem event fanout, including crash/debug paths via `register_die_notifier()`.
- Risks and study notes: registration is priority-ordered and may reject duplicate callbacks or duplicate priorities; robust rollback requires the chain to stay unchanged between forward and rollback passes, so RCU-managed mutation is explicitly unsafe there.
