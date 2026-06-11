# Research: sources/bpf-next/include/linux/rcuwait.h

Source group: `group-003806-dfad2a687614`
Grouped report: `Docs/researches/groups/group-003806-dfad2a687614_research.md`

## `sources/bpf-next/include/linux/rcuwait.h`
Purpose: lightweight single-waiter wait primitive using RCU-protected task pointer publication. It provides setup/teardown helpers and wait-event macros analogous to waitqueues.

Important symbols/config: `struct rcuwait` is assumed to contain only `task`; `prepare_to_rcuwait()` publishes `current` with `rcu_assign_pointer`, and `rcuwait_active()` reads it with `rcu_access_pointer`. The core macro `___rcuwait_wait_event` sets task state, checks the condition/signal, executes a sleep command, then calls `finish_rcuwait()`.

Dependencies/integration: depends on scheduler state handling, signal checks, and an out-of-line `rcuwait_wake_up()` whose barrier pairing is referenced in comments. It is suitable when callers serialize around wait registration themselves, not as a general multi-waiter queue.

Risks/study notes: the header explicitly says there is no built-in serialization; misuse around `task` publication/wakeup races is the main hazard.
