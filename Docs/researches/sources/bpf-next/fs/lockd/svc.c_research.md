# Research: sources/bpf-next/fs/lockd/svc.c

Source group: `group-003604-041b343ab1bb`
Grouped report: `Docs/researches/groups/group-003604-041b343ab1bb_research.md`

## `sources/bpf-next/fs/lockd/svc.c`
- Purpose: top-level lockd service lifecycle for the kernel NLM server. It owns module/sysctl parameters, per-net namespace startup/shutdown, RPC service registration, listener creation, grace-period management, request dispatch, and generic netlink get/set hooks.
- Important symbols/config: `lockd_up()` / `lockd_down()` are the public reference-counted entrypoints; `nlmsvc_serv`, `nlmsvc_users`, and `nlmsvc_mutex` serialize global service lifetime; per-net lifetime is tracked via `struct lockd_net::nlmsvc_users`. Tunables are `nlm_grace_period`, `nlm_timeout`, `nlm_udpport`, `nlm_tcpport`, plus sysctls under `fs/nfs/*`. `nlmsvc_program` binds NLM versions 1/3/4 and authentication via `lockd_authenticate()`.
- Dependencies/integration: depends heavily on SUNRPC server APIs (`svc_create`, `svc_recv`, `svc_xprt_create`, `svc_set_num_threads`), VFS grace helpers (`locks_start_grace`, `locks_end_grace`), per-net registration, procfs and generic netlink helpers from sibling lockd files, and host cleanup helpers such as `nlm_shutdown_hosts*()`. `nlmsvc_dispatch()` is the shared decode/execute/encode path consumed by version tables in `svcproc.c` / `svc4proc.c`.
- Risks: global and per-net refcounting interact, so ordering bugs can strand listeners or grace work; `lockd_down_net()` BUGs on underflow; address notifiers touch global `nlmsvc_serv`; listener creation requires both UDP and TCP, and cleanup aggressively destroys transports on failure.
- Study notes: compare `get_lockd_grace_period()` with `set_grace_period()` to understand restart semantics; netlink `lockd_nl_server_set_doit()` updates both per-net state and init-net legacy globals; callbacks are allowed to bypass `svc_set_client()` via `is_callback()`.
