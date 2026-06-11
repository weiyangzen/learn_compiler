# Research: sources/bpf-next/kernel/signal.c

Source group: `group-003936-341bfab8a4c5`
Grouped report: `Docs/researches/groups/group-003936-341bfab8a4c5_research.md`

## `sources/bpf-next/kernel/signal.c`
- Purpose: central Linux signal engine covering generation, queuing, delivery, default/handler behavior, group-stop and ptrace interactions, signal syscalls, compat ABI conversion, POSIX timer signal handling, and parent notification.
- Important symbols/config: queue/state helpers like `recalc_sigpending()`, `dequeue_signal()`, `send_signal_locked()`, `prepare_signal()`, `complete_signal()`, and `get_signal()`. Control-flow-heavy pieces include `ptrace_stop()`, `do_signal_stop()`, `do_jobctl_trap()`, `force_sig_*()` helpers, `do_sigaction()`, and `do_sigaltstack()`. `CONFIG_POSIX_TIMERS`, `CONFIG_COMPAT`, `CONFIG_DYNAMIC_SIGFRAME`, and many syscall-compat guards materially change available paths.
- Dependencies: integrates with scheduler task states, `sighand->siglock`, `tasklist_lock`, ptrace, cgroups freezer, pid namespaces, security hooks, audit, signalfd, POSIX timers, seccomp (`force_sig_seccomp()`), and user/kernel siginfo ABI helpers.
- Integration role: this is the bridge between pending signal state and actual task behavior. `__send_signal_locked()` queues or coalesces signals, `complete_signal()` chooses a thread to wake, and `get_signal()` is the main delivery state machine before returning to user mode.
- Risks: many paths depend on exact locking and ordering. The distinction between per-thread pending and shared pending is essential. Non-RT signals can lose detailed siginfo under pressure, while RT signals may fail with `-EAGAIN`. Group-stop, ptrace-stop, SIGCONT, and freezer interactions are race-sensitive and heavily encoded in `jobctl` bits.
- Study notes: read `get_signal()` as the top-level dispatcher: parent-notify cleanup, group exit, jobctl stop/trap handling, dequeue, ptrace mediation, then handler/default/fatal action. Also study `copy_siginfo_*` helpers because this file owns the signal ABI surface for native and compat userspace.
