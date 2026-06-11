# Research: sources/bpf-next/kernel/futex/waitwake.c

Source group: `group-003914-ecf58faf978d`
Grouped report: `Docs/researches/groups/group-003914-ecf58faf978d_research.md`

## `sources/bpf-next/kernel/futex/waitwake.c`
- Purpose: generic futex wait and wake paths, wake-op support, multi-wait support, and the core lost-wakeup ordering rules.
- Important symbols/config: the long ordering comment, wake helpers `__futex_wake_mark()` / `futex_wake_mark()`, wake entry `futex_wake()`, composite op `futex_wake_op()`, wait setup `futex_wait_setup()`, sleep helper `futex_do_wait()`, single wait `__futex_wait()` / `futex_wait()`, restart handling `futex_wait_restart()`, and multi-wait helpers `futex_wait_multiple_setup()` / `futex_wait_multiple()` / `futex_unqueue_multiple()`.
- Dependencies: futex hash/key helpers, wake_q, scheduler state transitions, freezer-aware wait state (`TASK_INTERRUPTIBLE|TASK_FREEZABLE`), restart blocks, and user-space atomic op support via arch hooks.
- Integration role: this is the common non-PI operational core used by both legacy and futex2 waits/wakes. Other futex files plug into it for PI, requeue, and syscall dispatch.
- Risks: correctness depends on the documented waiter-counter memory barriers. The code intentionally reads user memory under bucket locking to avoid absorbing wakeups incorrectly. Multi-wait setup is particularly subtle because it must enqueue several futexes without deadlocking or losing wake events.
- Study notes: start with the opening comment; it explains the entire waiter/waker memory-ordering contract. Then read `futex_wait_setup()` and `futex_wake()` as the canonical pair, and only after that study multi-wait support.
