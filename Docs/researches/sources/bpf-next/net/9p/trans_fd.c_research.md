# Research: sources/bpf-next/net/9p/trans_fd.c

Source group: `group-004025-3a2e0dc39bef`
Grouped report: `Docs/researches/groups/group-004025-3a2e0dc39bef_research.md`

## `sources/bpf-next/net/9p/trans_fd.c`
Purpose: generic 9P fd-backed transport, also reused by deprecated socket-based TCP/UNIX transports. It multiplexes outstanding 9P requests over blocking kernel file/socket objects using poll + workqueues.

Important symbols/configuration:
- `struct p9_conn` is the core mux state: sent/unsent request lists, current read/write request, poll wait slots, work items, and `wsched` bitfield (`Rworksched`, `Rpending`, `Wworksched`, `Wpending`).
- `struct p9_trans_fd` binds read/write `struct file *` handles to one `p9_conn`.
- `p9_fd_request`, `p9_fd_cancel`, `p9_fd_cancelled` implement the `p9_trans_module` request lifecycle.
- `p9_conn_cancel` is the error fanout path: sets `m->err`, marks all queued requests `REQ_STATUS_ERROR`, and invokes `p9_client_cb`.
- Transport modules exposed here: `p9_tcp_trans`, `p9_unix_trans`, `p9_fd_trans`.
- `MAXPOLLWADDR` limits how many wait queues can be registered per connection poll cycle.

Dependencies/integration:
- Depends on 9P core helpers from `net/9p/client.h` and `transport.h` such as `p9_tag_lookup`, `p9_parse_header`, `p9_client_cb`, `p9_req_get/put`, `v9fs_register_trans`.
- TCP/UNIX creation paths use kernel socket APIs, then convert sockets into `struct file *` via `sock_alloc_file`.
- Registered at module init as selectable 9P transports.

Risks:
- Concurrency is delicate: request list transitions, status updates, and work scheduling rely on spinlocks plus atomic bitops; misordering would corrupt request state.
- `p9_fd_read` snapshots `f_pos` into a local `pos`, but `p9_fd_write` writes through `ts->wr->f_pos` directly; mixed shared file state could matter for unusual non-socket fds.
- `p9_pollwait` has only two wait slots; additional poll wait addresses are dropped with a debug error.
- `p9_fd_open` intentionally races on `f_flags |= O_NONBLOCK`; comment documents this as tolerated, but behavior depends on userspace/concurrent mounts not undoing flags.
- `p9_fd_close` does unconditional `fput` on both `rd` and `wr`; if they alias, double `fput` is intentional only because `fget` was performed separately for `fd` transport, while socket path adds a separate `get_file`.

Study notes:
- Read `p9_read_work` and `p9_write_work` as the main protocol engine.
- The file is a good reference for how the Linux 9P core expects transports to drive `REQ_STATUS_*` transitions and callbacks.
