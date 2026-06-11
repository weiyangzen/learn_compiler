# Research: sources/bpf-next/net/sunrpc/rpcb_clnt.c

Source group: `group-004145-32445d84fa23`
Grouped report: `Docs/researches/groups/group-004145-32445d84fa23_research.md`

## `sources/bpf-next/net/sunrpc/rpcb_clnt.c`
- **Purpose:** In-kernel rpcbind client for service registration and remote port lookup, supporting rpcbind protocol versions 2, 3, and 4.
- **Important symbols:** `rpcb_create_local`, `rpcb_register`, `rpcb_v4_register`, `rpcb_getport_async`, `rpcb_getport_done`, `rpcb_call_async`, `rpcb_register_call`, and the XDR helpers `rpcb_enc_mapping`, `rpcb_enc_getaddr`, `rpcb_dec_getport`, `rpcb_dec_getaddr`.
- **Protocol/config detail:** Version fallback is explicit: IPv4 remote lookups use `rpcb_next_version` (`v2 GETPORT` only), IPv6 uses `rpcb_next_version6` (`v4`, then `v3`, then fail). Local registration prefers AF_LOCAL sockets, then falls back to loopback TCP/port 111.
- **Dependencies/integration:** Uses `rpc_create`, `rpc_bind_new_program`, `rpc_call_sync`, `rpc_run_task`, transport binding waitqueues, and per-net `sunrpc_net` fields `rpcb_local_clnt`, `rpcb_local_clnt4`, `rpcb_users`, `rpcb_is_af_local`.
- **Lifecycle/risk points:** Async lookup allocates `rpcbind_args`, holds an `rpc_xprt` ref, and wakes `xprt->binding` waiters in `rpcb_map_release`; getting that release path wrong would deadlock transport binding. Version downgrade is driven by `-EPROTONOSUPPORT`, while a zero returned port is converted to `-EACCES`.
- **Integration role:** Server-side registration code in `svc.c` depends on `rpcb_register` / `rpcb_v4_register`; client autobind logic depends on `rpcb_getport_async` to resolve remote program ports.
- **Study notes:** Read this in two halves: local rpcbind client bootstrap/reference counting first, then async remote lookup state machine second.
