# Research: sources/bpf-next/fs/eventpoll.c

Source group: `group-003564-fafe221e8bf8`
Grouped report: `Docs/researches/groups/group-003564-fafe221e8bf8_research.md`

## `sources/bpf-next/fs/eventpoll.c`
- **Purpose:** Full `epoll` implementation: monitored-fd registration, ready-list management, callback-driven wakeups, nested-epoll loop prevention, event delivery, and optional busy-poll tuning.
- **Important symbols/config:** `struct eventpoll`, `struct epitem`, `struct eppoll_entry`, `ep_insert()`, `ep_remove()`, `ep_modify()`, `ep_poll_callback()`, `ep_send_events()`, `ep_poll()`, `do_epoll_ctl()`, `do_epoll_wait()`, cycle/path checks (`ep_loop_check*`, `reverse_path_check*`). `CONFIG_NET_RX_BUSY_POLL`, `CONFIG_PM_SLEEP`, `CONFIG_PROC_FS`, `CONFIG_COMPAT`, `CONFIG_SYSCTL`, `CONFIG_DEBUG_LOCK_ALLOC` all alter behavior.
- **Dependencies:** Built on VFS poll/waitqueue hooks, RB trees, RCU/hlist linkage from watched files back to epoll, wakeup sources, sysctl, anon inodes, signal-mask helpers, and NAPI busy-poll support.
- **Integration role:** Central readiness multiplexer for Linux. It attaches poll wait entries to arbitrary pollable files, collects readiness in `rdllist`/`ovflist`, and exports the `epoll_create*`, `epoll_ctl`, `epoll_wait`, `epoll_pwait*` syscalls.
- **Risks:** This is race-sensitive core kernel code: three-tier locking (`epnested_mutex` -> `ep->mtx` -> `ep->lock`), RCU-protected waitqueue teardown, nested epoll cycle/path explosion control, wakeup-source lifetime, and ready-list overflow handling during userspace copies.
- **Study notes:** The core flow is: `epoll_ctl(ADD)` allocates `epitem` and installs poll callbacks; target wakeups hit `ep_poll_callback()`; wait syscalls drain ready events through `ep_send_events()`. The large comments are essential because the correctness argument is mostly about lock ordering and wakeup races, not just data structures.
