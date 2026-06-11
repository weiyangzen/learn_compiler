# Research: sources/bpf-next/kernel/locking/semaphore.c

Source group: `group-003921-8e3a10701592`
Grouped report: `Docs/researches/groups/group-003921-8e3a10701592_research.md`

## `sources/bpf-next/kernel/locking/semaphore.c`
- Purpose: counting semaphore implementation with sleeping waiters and IRQ-safe internal spinlock protection.
- Important symbols/config: public APIs `down()`, `down_interruptible()`, `down_killable()`, `down_trylock()`, `down_timeout()`, `up()`. Slowpath is `___down_common()` via wrappers `__down_*`; waiter state is `struct semaphore_waiter { task, up }`; wakeup is `__up()`. Optional hung-task owner tracking exists under `CONFIG_DETECT_HUNG_TASK_BLOCKER`.
- Dependencies: uses raw spinlocks with IRQ save/restore, wait-queue-like linked list via `first_waiter`, scheduler timeouts/signals, wake queues, and trace lock contention.
- Integration role: provides the older, less ownership-strict sleeping semaphore primitive where `up()` may be called by any context/task.
- Risks: return convention for `down_trylock()` is inverted compared with mutex/spinlock trylock; ownership is not enforced, so misuse is easier; waiter list is private and singly rooted via `first_waiter`, not a generic waitqueue head.
- Study notes: much simpler than mutex/rwsem code; the main semantic difference is “counting + non-owner release.”
