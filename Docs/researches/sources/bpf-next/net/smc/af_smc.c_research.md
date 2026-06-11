# Research: sources/bpf-next/net/smc/af_smc.c

Source group: `group-004140-985e3e2243ae`
Grouped report: `Docs/researches/groups/group-004140-985e3e2243ae_research.md`

## `sources/bpf-next/net/smc/af_smc.c`
- Purpose: main AF_SMC socket-family implementation. It exposes `proto_ops`, owns socket lifecycle (`create`, `bind`, `listen`, `accept`, `connect`, `sendmsg`, `recvmsg`, `poll`, `shutdown`, `release`), runs CLC handshake over an internal TCP socket, chooses SMC-R vs SMC-D, and falls back to plain TCP when negotiation or capability checks fail.
- Important symbols/configuration:
  - Global serialization and execution context: `smc_server_lgr_pending`, `smc_client_lgr_pending`, `smc_tcp_ls_wq`, `smc_hs_wq`, `smc_close_wq`.
  - Protocol objects: `smc_proto`, `smc_proto6`, `smc_v4_hashinfo`, `smc_v6_hashinfo`, `smc_sock_ops`, `smc_sock_family_ops`.
  - Fallback plumbing: `smc_switch_to_fallback()`, `smc_connect_fallback()`, callback replacement/restoration helpers, `smc_restore_fallback_changes()`.
  - Handshake paths: `__smc_connect()`, `smc_connect_rdma()`, `smc_connect_ism()`, `smc_listen_work()`, `smc_connect_clc()`, `smc_connect_check_aclc()`.
  - Device selection and versioning: `smc_find_proposal_devices()`, `smc_find_rdma_device()`, `smc_find_ism_device()`, v2-specific device selection helpers, `SMC_LIMIT_HS` netlink/sockopt handling.
- Dependencies:
  - Heavy coupling to `smc_clc`, `smc_cdc`, `smc_llc`, `smc_core`, `smc_ib`, `smc_ism`, `smc_pnet`, `smc_tx`, `smc_rx`, `smc_close`, `smc_stats`, `smc_inet`, `smc_hs_bpf`.
  - Uses kernel socket/TCP internals extensively: callback swapping, `icsk_af_ops`, accept queues, `sock_hold/sock_put`, workqueues, per-net registration.
- Integration role:
  - This is the orchestration layer between user-visible sockets and transport-specific machinery.
  - It owns the internal TCP “CLC socket” (`clcsock`) and decides whether data plane traffic stays on TCP fallback or moves to SMC shared-memory/RDMA paths.
  - Module init wires per-net state, netlink, ISM/RDMA clients, workqueues, proto registration, and a static branch `tcp_have_smc`.
- Risks:
  - State/refcount complexity is high: many `sock_hold/sock_put`, async workers, and passive-close paths depend on exact transitions.
  - Fallback rewires file private data and TCP callbacks; incorrect restoration would break wakeups or socket ownership.
  - Listen/connect logic mixes TCP, CLC, LLC, and SMC state machines; error handling is reason-code-heavy and easy to regress.
  - Concurrency hotspots include accept queue handling, link-group creation locks, callback locks, and workqueue-driven connect/listen/close flows.
- Study notes:
  - Best reading order is `smc_create()` -> `smc_connect()`/`smc_listen()` -> worker functions -> fallback handling -> module init/exit.
  - Track `smc->clcsock` carefully; almost every path either mirrors settings to it or delegates to it under fallback.
  - The file distinguishes SMC-R and SMC-D at handshake time, then hands steady-state data movement to `smc_tx`/`smc_rx`.
