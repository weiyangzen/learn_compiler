# Research: sources/bpf-next/kernel/umh.c

Source group: `group-003953-088e9169ace1`
Grouped report: `Docs/researches/groups/group-003953-088e9169ace1_research.md`

## `sources/bpf-next/kernel/umh.c`
- Purpose: kernel usermode-helper framework for preparing, launching, waiting on, throttling, and administratively disabling helper processes executed from kernel context.
- Important symbols: `call_usermodehelper_setup()`, `call_usermodehelper_exec()`, `call_usermodehelper()`; async/sync workers `call_usermodehelper_exec_async()` / `_sync()` / `_work()`; global disable state around `usermodehelper_disabled`, `running_helpers`, and `umhelper_sem`.
- Dependencies/config: uses workqueues, kernel creds, `kernel_execve`, freezer integration, sysctl capability masks under `CONFIG_SYSCTL`, and optional `CONFIG_STATIC_USERMODEHELPER`.
- Integration role: standard launch path for kmod and other kernel subsystems needing userspace execution, with centralized policy over credentials, affinity, and suspend-time blocking.
- Risks: ownership/freeing of `subprocess_info` is deliberately split between waiter and worker using `xchg(&complete, NULL)`; this is easy to break. Disable-depth and helper-count synchronization must prevent new launches during suspend without leaking in-flight helpers.
- Study notes: follow the lifetime carefully: setup allocates, exec queues work, worker forks thread and eventually `umh_complete()` either signals a waiter or frees state. The sysctl handlers only drop capabilities, never add them.
