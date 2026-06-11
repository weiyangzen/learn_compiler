# Research: sources/bpf-next/net/sunrpc/svc.c

Source group: `group-004145-32445d84fa23`
Grouped report: `Docs/researches/groups/group-004145-32445d84fa23_research.md`

## `sources/bpf-next/net/sunrpc/svc.c`
- **Purpose:** High-level RPC server core: thread-pool topology, service creation/destruction, rpcbind registration, request decoding/dispatch, and reply preparation.
- **Important symbols:** Pool-mode machinery (`svc_pool_map_*`, module param `pool_mode`), service lifecycle (`svc_create`, `svc_create_pooled`, `svc_destroy`), thread management (`svc_new_thread`, `svc_set_num_threads`, `svc_exit_thread`), rpcbind integration (`svc_bind`, `svc_register`, `svc_rpcb_cleanup`), and request processing (`svc_process_common`, `svc_process`, `svc_process_bc`).
- **Dispatch path:** `svc_process` initializes response buffers, decodes RPC header, authenticates via `svc_authenticate`, chooses a program/version/procedure via `pg_init_request`, runs the procedure dispatcher, then encodes/sends or drops the reply.
- **Dependencies/integration:** Depends on `svcauth`, `svc_xprt`, rpcbind client code, service program/version/procedure tables, and transport flags such as `XPT_CONG_CTRL`.
- **Risk points:** Request error paths are dense and correctness-sensitive: auth verifier placement, `rq_accept_statp`, congestion-control version rejection, and backchannel handling all branch through the same core routine. Thread-pool map state also has global lifetime rules enforced by `svc_pool_map_get/put`.
- **Configuration role:** `pool_mode` is a runtime knob (`auto`, `global`, `percpu`, `pernode`) that changes how server threads are distributed across pools and CPUs/nodes.
- **Study notes:** Read `svc_process_common` as the protocol engine, and separately read the pool/thread code as operational infrastructure.
