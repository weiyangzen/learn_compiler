# Research: sources/bpf-next/net/sunrpc/xprt.c

Source group: `group-004146-af056b63ab32`
Grouped report: `Docs/researches/groups/group-004146-af056b63ab32_research.md`

## `sources/bpf-next/net/sunrpc/xprt.c`
Purpose: generic RPC client transport core: transport registration, request slot allocation, send/receive queueing, reply matching by XID, timeout/congestion handling, connect/disconnect orchestration, and transport object lifetime.

Important symbols/configuration:
- Transport registry: `xprt_register_transport`, `xprt_unregister_transport`, `xprt_find_transport_ident`, internal `xprt_class_find_by_*`.
- Write serialization: `xprt_reserve_xprt[_cong]`, `xprt_release_xprt[_cong]`, `xprt_lock_write`, `xprt_release_write`.
- Congestion control: `xprt_request_get_cong`, `xprt_adjust_cwnd`, `xprt_clear_congestion_window_wait`.
- Receive matching: `xprt_lookup_rqst`, RB-tree helpers `xprt_request_rb_*`, pinning helpers `xprt_pin_rqst` / `xprt_unpin_rqst`.
- Transmit/receive queues: `xprt_request_enqueue_transmit`, `xprt_request_enqueue_receive`, `xprt_transmit`, dequeue helpers.
- Request slots: `xprt_alloc_slot`, `xprt_free_slot`, dynamic slot allocation.
- Timeouts/disconnect: `xprt_adjust_timeout`, `xprt_connect`, `xprt_force_disconnect`, `xprt_conditional_disconnect`, `xprt_disconnect_done`, autodisconnect timer/workqueue.
- Object lifecycle: `xprt_alloc`, `xprt_create_transport`, `xprt_destroy`, `xprt_get` / `xprt_put`.

Dependencies/integration role:
- Central client-side coordination layer under per-transport ops (`send_request`, `connect`, `close`, `prepare_request`, `wait_for_reply_request`, etc.).
- Uses `timer.c` RTT helpers, sysfs registration/destruction hooks, backchannel helpers, and SUNRPC task/wait-queue infrastructure.
- Supplies transport state and queue metrics that sysfs exposes.

Risks:
- Many concurrent state machines interact: `XPRT_LOCKED`, `XPRT_WRITE_SPACE`, `XPRT_CLOSE_WAIT`, `XPRT_CONNECTING`, RB-tree receive queue, and list-based transmit/backlog queues.
- Request pinning around receive processing is subtle; dequeue paths must wait for pins to drain.
- Disconnect/autoclose paths intentionally reuse the send lock; incorrect ordering would deadlock or miss wakeups.

Study notes:
- Read in layers:
- registration/object setup,
- request slot lifecycle,
- send path (`enqueue_transmit` -> `prepare_transmit` -> `xprt_transmit`),
- receive path (`enqueue_receive` -> `xprt_lookup_rqst` -> `xprt_complete_rqst`),
- timeout/disconnect logic.
- `xprt_request_transmit` is the best single function for call-send semantics.
