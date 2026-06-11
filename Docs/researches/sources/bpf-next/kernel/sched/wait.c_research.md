# Research: sources/bpf-next/kernel/sched/wait.c

Source group: `group-003936-341bfab8a4c5`
Grouped report: `Docs/researches/groups/group-003936-341bfab8a4c5_research.md`

## `sources/bpf-next/kernel/sched/wait.c`
- Purpose: core waitqueue implementation for generic sleep/wake coordination. It initializes waitqueue heads, adds/removes waiters, performs wakeups, and provides the common prepare/finish helpers used by higher-level blocking APIs.
- Important symbols: `__init_waitqueue_head()`, `add_wait_queue*()`, `remove_wait_queue()`, `__wake_up*()`, `prepare_to_wait*()`, `finish_wait()`, `wait_woken()`, and `woken_wake_function()`. `WQ_FLAG_EXCLUSIVE`, `WQ_FLAG_PRIORITY`, and `WQ_FLAG_WOKEN` drive queue ordering and wake semantics.
- Dependencies/config: built on `sched.h` internals, list manipulation, task state transitions, and spinlocks with IRQ save/restore. The wake path relies on callback-style wait entries (`wq_entry->func`) rather than hardcoding task wake logic.
- Integration role: this is the scheduler-facing substrate behind many kernel waits. `__wake_up_common()` is the central scanner, and variants mainly differ in lock ownership and wake flags like `WF_SYNC` / `WF_CURRENT_CPU`.
- Risks: correctness depends on subtle lock and memory-order rules. `prepare_to_wait()` intentionally sets task state after queue insertion; `wait_woken()` and `woken_wake_function()` use paired barriers to avoid missed wakeups. Priority-exclusive waiters can consume an event before later waiters run.
- Study notes: trace the lifecycle `init_wait_entry()` -> `prepare_to_wait_event()` -> `__wake_up_common()` -> `autoremove_wake_function()`/`finish_wait()`. Compare exclusive vs non-exclusive wake counts and note that `__wake_up_common()` keeps scanning when `try_to_wake_up()`-style callbacks report failure.
