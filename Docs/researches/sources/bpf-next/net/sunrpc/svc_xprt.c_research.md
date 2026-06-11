# Research: sources/bpf-next/net/sunrpc/svc_xprt.c

Source group: `group-004145-32445d84fa23`
Grouped report: `Docs/researches/groups/group-004145-32445d84fa23_research.md`

## `sources/bpf-next/net/sunrpc/svc_xprt.c`
- **Purpose:** Server-side transport registry and runtime transport management: listener creation, transport enqueue/dequeue, temporary connection aging, deferred requests, and transport destruction.
- **Important symbols:** Class registry (`svc_reg_xprt_class`, `svc_unreg_xprt_class`, `svc_print_xprts`), transport lifecycle (`svc_xprt_init`, `svc_xprt_create`, `svc_xprt_close`, `svc_xprt_destroy_all`, `svc_delete_xprt`), scheduling (`svc_xprt_enqueue`, `svc_xprt_received`, `svc_recv`, `svc_send`), and deferral (`svc_defer`, `svc_revisit`, `svc_deferred_recv`).
- **Execution model:** Transports advertise readiness with `XPT_*` bits; `svc_xprt_enqueue` moves ready transports onto a pool-local lightweight queue; service threads call `svc_recv`, dequeue a transport, receive a request, reserve reply space/slots, and pass the request to `svc_process`.
- **Dependencies/integration:** Bridges service threads from `svc.c` with transport-class implementations (`xpo_create`, `xpo_recvfrom`, `xpo_sendto`, `xpo_accept`, `xpo_free`, etc.), rpcbind cleanup, backchannel state, and cache deferral callbacks.
- **Concurrency/risk points:** Memory barriers around `XPT_BUSY`, slot accounting, and `xpt_reserved` are essential to avoid lost wakeups. Temporary-transport aging mutates live lists under `sv_lock`. Deferred requests transfer ownership of transport context and must be paired with revisit/free paths.
- **Configuration role:** `svc_rpc_per_connection_limit` limits concurrent outstanding RPCs per connection; `svc_conn_age_period` governs temp connection aging.
- **Study notes:** The key mental model is “transport readiness bits + per-pool ready queue + one service thread owns a transport while `XPT_BUSY` is set.”
