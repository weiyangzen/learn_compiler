# Research: sources/bpf-next/kernel/seccomp.c

Source group: `group-003936-341bfab8a4c5`
Grouped report: `Docs/researches/groups/group-003936-341bfab8a4c5_research.md`

## `sources/bpf-next/kernel/seccomp.c`
- Purpose: full seccomp implementation for strict mode and filter mode, including classic-BPF filter validation, per-task filter trees, thread synchronization, userspace notification, and logging/sysctl support.
- Important symbols/config: internal `SECCOMP_MODE_DEAD`; under `CONFIG_SECCOMP_FILTER`, the key types are `struct seccomp_filter`, `struct notification`, `struct seccomp_knotif`, and `struct seccomp_kaddfd`. `seccomp_check_filter()` rewrites/validates cBPF loads against `struct seccomp_data`. `seccomp_run_filters()` walks the filter chain and picks the lowest-priority action value.
- Dependencies: tightly coupled to task seccomp state, BPF program loading/execution, syscall register access, refcounting, waitqueues, anon-inode file descriptors, ptrace, audit, sysctl, and optional compat/checkpoint-restore/debug features.
- Integration role: `do_seccomp()` is the common entry for the syscall and `prctl`. `seccomp_assign_mode()` flips task mode and syscall work flags. Filter mode builds a linked filter tree via `prev`, optionally syncs that tree across threads, and may expose a notification FD to userspace.
- Risks: this file is heavy on concurrency and lifecycle rules. The split between `refs` and `users` is subtle but central. TSYNC depends on `siglock` and `cred_guard_mutex`. Notification handling has state transitions (`INIT` -> `SENT` -> `REPLIED`) plus addfd side channels and interruption recovery.
- Study notes: the allow-cache is not a general result cache; it only marks syscalls that the filter can prove are always `ALLOW` for a given arch/syscall number. For execution flow, follow `__secure_computing()` -> `__seccomp_filter()` -> action-specific handling (`ERRNO`, `TRAP`, `TRACE`, `USER_NOTIF`, `LOG`, `KILL_*`).
