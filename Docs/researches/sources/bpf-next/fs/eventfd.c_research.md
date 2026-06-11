# Research: sources/bpf-next/fs/eventfd.c

Source group: `group-003564-fafe221e8bf8`
Grouped report: `Docs/researches/groups/group-003564-fafe221e8bf8_research.md`

## `sources/bpf-next/fs/eventfd.c`
- **Purpose:** Implements `eventfd` kernel object and syscalls, providing a 64-bit counter file descriptor for event notification between user space and kernel subsystems.
- **Important symbols/config:** `struct eventfd_ctx`, `eventfd_signal_mask()`, `eventfd_ctx_do_read()`, `eventfd_ctx_remove_wait_queue()`, `eventfd_read()`, `eventfd_write()`, `eventfd_ctx_fdget()/fileget()`, `do_eventfd()`, syscalls `eventfd2`/`eventfd`. Supports `EFD_SEMAPHORE`, `EFD_NONBLOCK`, `EFD_CLOEXEC`; fdinfo support under `CONFIG_PROC_FS`.
- **Dependencies:** Uses anon inodes, wait queues, krefs, poll semantics, IDA-assigned IDs, fd helper macros (`FD_PREPARE`, `fd_publish`), and user-copy helpers.
- **Integration role:** Serves as a generic kernel/userspace signaling primitive and a pollable file object. Other kernel code can signal it via exported APIs without sleeping.
- **Risks:** Counter semantics are subtle: user writes may block on overflow avoidance, kernel `eventfd_signal_mask()` intentionally allows saturation at `ULLONG_MAX`, and recursion via nested waitqueue wakeups is guarded by `current->in_eventfd`.
- **Study notes:** Separate user-path semantics from kernel-signal semantics. The lock on `ctx->wqh` protects both count and wakeups; many comments explain the polling memory-order assumptions.
