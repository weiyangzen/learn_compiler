# Research: sources/bpf-next/include/linux/wait.h

Source group: `group-003823-d232530a05ff`
Grouped report: `Docs/researches/groups/group-003823-d232530a05ff_research.md`

## `sources/bpf-next/include/linux/wait.h`
Core waitqueue implementation header: entry/head structures, add/remove/wake primitives, and the large family of `wait_event*` macros. Important symbols are `struct wait_queue_entry`, `struct wait_queue_head`, `default_wake_function`, `prepare_to_wait*()`, `finish_wait()`, and the `___wait_event()` macro pattern that underpins interruptible, killable, timeout, locked, and idle waits. This is widely integrated across the kernel; major study risks are memory-ordering requirements (`waitqueue_active()`/`wq_has_sleeper()` comments), exclusive waiter semantics, and macro control flow that can hide lock dropping and signal handling.
