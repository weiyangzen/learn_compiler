## `sources/bpf-next/net/sunrpc/rpc_pipe.c`
- **Purpose:** Implements `rpc_pipefs`, the kernel/userspace control filesystem used by SunRPC clients and auth helpers (notably gssd) for upcalls, downcalls, per-client directories, and cache-related files.
- **Important symbols:** `rpc_queue_upcall`, `rpc_pipe_generic_upcall`, `rpc_mkpipe_dentry`, `rpc_unlink`, `rpc_create_client_dir`, `rpc_create_cache_dir`, `rpc_pipefs_init_net`, `rpc_get_sb_net`, `gssd_running`. `struct rpc_pipe` state is driven by `nreaders`, `nwriters`, `pipe`, `in_upcall`, `pipelen`, `queue_timeout`, and `ops`.
- **Filesystem/config role:** Registers `rpc_pipe_fs_type` as `rpc_pipefs`; `rpc_fill_super` builds top-level directories (`lockd`, `mount`, `nfs`, `cache`, `nfsd`, etc.) plus a dummy `gssd/clntXX/gssd` pipe and `info` file to satisfy userland expectations.
- **Dependencies/integration:** Tied to `sunrpc_net` (`pipefs_sb`, `pipefs_sb_lock`, `gssd_dummy`), `rpciod_workqueue` for delayed timeout purging, notifier chains for mount/umount events, and cache file ops from `linux/sunrpc/cache.h`.
- **Concurrency/lifetime risks:** Heavy lock interplay between inode locks, `pipe->lock`, waitqueues, and delayed work. `pipe->dentry` is explicitly “borrowed”, so teardown order matters. Read-side per-file `private_data` holds in-flight messages that must be unlinked/destroyed correctly on release.
- **Study notes:** Follow the message lifecycle: `rpc_queue_upcall` -> `rpc_pipe_read` moves items from `pipe` to `in_upcall` -> `ops->upcall` copies data -> message destroyed on completion/error. The other major path is mount population plus client/cache directory object creation.

## `sources/bpf-next/net/sunrpc/rpcb_clnt.c`
- **Purpose:** In-kernel rpcbind client for service registration and remote port lookup, supporting rpcbind protocol versions 2, 3, and 4.
- **Important symbols:** `rpcb_create_local`, `rpcb_register`, `rpcb_v4_register`, `rpcb_getport_async`, `rpcb_getport_done`, `rpcb_call_async`, `rpcb_register_call`, and the XDR helpers `rpcb_enc_mapping`, `rpcb_enc_getaddr`, `rpcb_dec_getport`, `rpcb_dec_getaddr`.
- **Protocol/config detail:** Version fallback is explicit: IPv4 remote lookups use `rpcb_next_version` (`v2 GETPORT` only), IPv6 uses `rpcb_next_version6` (`v4`, then `v3`, then fail). Local registration prefers AF_LOCAL sockets, then falls back to loopback TCP/port 111.
- **Dependencies/integration:** Uses `rpc_create`, `rpc_bind_new_program`, `rpc_call_sync`, `rpc_run_task`, transport binding waitqueues, and per-net `sunrpc_net` fields `rpcb_local_clnt`, `rpcb_local_clnt4`, `rpcb_users`, `rpcb_is_af_local`.
- **Lifecycle/risk points:** Async lookup allocates `rpcbind_args`, holds an `rpc_xprt` ref, and wakes `xprt->binding` waiters in `rpcb_map_release`; getting that release path wrong would deadlock transport binding. Version downgrade is driven by `-EPROTONOSUPPORT`, while a zero returned port is converted to `-EACCES`.
- **Integration role:** Server-side registration code in `svc.c` depends on `rpcb_register` / `rpcb_v4_register`; client autobind logic depends on `rpcb_getport_async` to resolve remote program ports.
- **Study notes:** Read this in two halves: local rpcbind client bootstrap/reference counting first, then async remote lookup state machine second.

## `sources/bpf-next/net/sunrpc/sched.c`
- **Purpose:** Core RPC task scheduler/state machine for synchronous and asynchronous client RPC work, including waitqueues, timers, task execution, and task/buffer memory pools.
- **Important symbols:** `rpc_sleep_on*`, `rpc_wake_up*`, `rpc_execute`, `__rpc_execute`, `rpc_prepare_task`, `rpc_exit_task`, `rpc_new_task`, `rpc_put_task`, `rpc_malloc`, `rpc_free`, `rpc_init_mempool`, `rpc_destroy_mempool`, plus workqueues `rpciod_workqueue` and `xprtiod_workqueue`.
- **Execution model:** Tasks transition through callback/action functions in `tk_action`/`tk_callback`; sleep state is represented with `RPC_TASK_QUEUED`, run state with `RPC_TASK_RUNNING`, completion with `RPC_TASK_ACTIVE`. Async tasks are re-queued on workqueues; sync tasks block on bits.
- **Dependencies/integration:** Central dependency for most client-side SunRPC code. Waitqueues back transport binding and timer-based retries; `rpc_count_iostats` and tracepoints are wired into task completion; `xprt_release` and client refs are released here.
- **Concurrency/risk points:** Correctness depends on ordering between queued/running bits, queue locks, timer list operations, and lockless state checks. The comments around `rpc_make_runnable` and `__rpc_execute` are important because dereferencing a task after clearing running can race with final free.
- **Memory behavior:** Small request buffers/tasks use slab+mempool fallback to keep async progress under pressure; workers may switch to `PF_MEMALLOC` when the transport lock holder or swapper path needs it.
- **Study notes:** The best entry points are `rpc_execute` for the high-level flow and `rpc_sleep_on_timeout` / `rpc_wake_up_status` for queue semantics.

## `sources/bpf-next/net/sunrpc/socklib.c`
- **Purpose:** Shared socket/XDR helpers for copying receive data from `sk_buff`s into `xdr_buf`s and sending `xdr_buf` contents out through sockets.
- **Important symbols:** `csum_partial_copy_to_xdr`, `xdr_partial_copy_from_skb`, `xdr_skb_read_bits`, `xprt_sock_sendmsg`, `xprt_send_kvec`, `xprt_send_pagedata`, `xprt_send_rm_and_kvec`.
- **Receive path detail:** `xdr_partial_copy_from_skb` walks head/pages/tail of an `xdr_buf`, optionally allocating sparse pages and optionally accumulating checksum state while copying.
- **Send path detail:** `xprt_sock_sendmsg` handles record markers for stream RPC (`rpc_fraghdr marker`), partial sends via `base`, and the three-part `xdr_buf` layout (head/pages/tail).
- **Dependencies/integration:** Depends on kernel socket APIs, `sk_buff` checksum helpers, and the SunRPC `xdr_buf` layout. This is low-level infrastructure used by transport implementations rather than policy code.
- **Risk points:** Partial-send accounting is subtle: callers must use `sent_p` and `base` correctly to resume. Sparse-page receive allocation can fail partway through and returns partial progress. Checksum validation can reject otherwise copied data.
- **Study notes:** Read this alongside `socklib.h` and transport code that supplies `xdr_buf`s; the head/pages/tail split explains most of the complexity.

## `sources/bpf-next/net/sunrpc/socklib.h`
- **Purpose:** Minimal internal header exposing the two shared socket helper entry points.
- **Important symbols:** `csum_partial_copy_to_xdr` and `xprt_sock_sendmsg`.
- **Integration role:** Used by SunRPC transport implementations that need shared skb-to-XDR receive logic and generic socket send logic.
- **Risk/study notes:** No policy here; the important context lives in `socklib.c`. The ABI surface is intentionally small.

## `sources/bpf-next/net/sunrpc/stats.c`
- **Purpose:** Exposes client/server RPC statistics via `/proc/net/rpc` and maintains per-operation I/O latency/byte counters for RPC clients.
- **Important symbols:** `rpc_proc_show`, `svc_seq_show`, `rpc_alloc_iostats`, `rpc_count_iostats_metrics`, `rpc_count_iostats`, `rpc_clnt_show_stats`, `rpc_proc_register`, `svc_proc_register`, `rpc_proc_init`.
- **Procfs role:** `rpc_proc_show` dumps generic client protocol counters from `struct rpc_stat`; `svc_seq_show` dumps server counters from `struct svc_stat`; per-net proc directory is created under `net->proc_net` as `rpc`.
- **Dependencies/integration:** Tied to `rpc_program` / `rpc_version` / `rpc_procinfo` tables, transport `print_stats` hooks, per-op `cl_metrics`, and SunRPC per-net state (`sunrpc_net.proc_net_rpc`).
- **Risk points:** Stats are intentionally approximate snapshots; counts can race with live updates. Per-op aggregation in `rpc_clnt_show_stats` walks parent-clone chains and assumes matching `cl_metrics` layout.
- **Study notes:** Useful companion file for understanding how procedure tables in `rpcb_clnt.c` or service version tables become user-visible counters.

## `sources/bpf-next/net/sunrpc/sunrpc.h`
- **Purpose:** Small internal SunRPC header for shared private helpers and declarations.
- **Important symbols:** `struct rpc_buffer` (header for dynamically allocated RPC request/reply storage), `sock_is_loopback`, and forward declarations for notifier/auth/service helpers.
- **Integration role:** `struct rpc_buffer` is used by `sched.c`’s `rpc_malloc`/`rpc_free`; `sock_is_loopback` is a generic transport helper.
- **Risk/study notes:** Minimal file, but it marks what the SunRPC core considers internal glue rather than public API.

## `sources/bpf-next/net/sunrpc/sunrpc_syms.c`
- **Purpose:** Module-level init/exit and exported per-network-namespace lifecycle for the SunRPC core.
- **Important symbols:** `sunrpc_net_id`, `sunrpc_init_net`, `sunrpc_exit_net`, `sunrpc_net_ops`, `init_sunrpc`, `cleanup_sunrpc`.
- **Initialization order:** Brings up mempools/workqueues first, then auth, cache infra, per-net subsystem, `rpc_pipefs`, sysfs/debugfs/sysctl, and finally socket transports. Exit reverses that order and ends with `rcu_barrier()`.
- **Dependencies/integration:** Orchestrates `rpc_proc_*`, auth caches, `rpc_pipefs_*`, sysfs/debugfs, client and server socket transports, and per-net `struct sunrpc_net` setup/teardown.
- **Risk points:** Ordering is critical because many subsystems hold per-net state or RCU callbacks. `WARN_ON_ONCE(!list_empty(&sn->all_clients))` shows teardown expects all clients to be gone before per-net exit completes.
- **Study notes:** This is the top-level map of the subsystem. If tracing startup/shutdown bugs, start here.

## `sources/bpf-next/net/sunrpc/svc.c`
- **Purpose:** High-level RPC server core: thread-pool topology, service creation/destruction, rpcbind registration, request decoding/dispatch, and reply preparation.
- **Important symbols:** Pool-mode machinery (`svc_pool_map_*`, module param `pool_mode`), service lifecycle (`svc_create`, `svc_create_pooled`, `svc_destroy`), thread management (`svc_new_thread`, `svc_set_num_threads`, `svc_exit_thread`), rpcbind integration (`svc_bind`, `svc_register`, `svc_rpcb_cleanup`), and request processing (`svc_process_common`, `svc_process`, `svc_process_bc`).
- **Dispatch path:** `svc_process` initializes response buffers, decodes RPC header, authenticates via `svc_authenticate`, chooses a program/version/procedure via `pg_init_request`, runs the procedure dispatcher, then encodes/sends or drops the reply.
- **Dependencies/integration:** Depends on `svcauth`, `svc_xprt`, rpcbind client code, service program/version/procedure tables, and transport flags such as `XPT_CONG_CTRL`.
- **Risk points:** Request error paths are dense and correctness-sensitive: auth verifier placement, `rq_accept_statp`, congestion-control version rejection, and backchannel handling all branch through the same core routine. Thread-pool map state also has global lifetime rules enforced by `svc_pool_map_get/put`.
- **Configuration role:** `pool_mode` is a runtime knob (`auto`, `global`, `percpu`, `pernode`) that changes how server threads are distributed across pools and CPUs/nodes.
- **Study notes:** Read `svc_process_common` as the protocol engine, and separately read the pool/thread code as operational infrastructure.

## `sources/bpf-next/net/sunrpc/svc_xprt.c`
- **Purpose:** Server-side transport registry and runtime transport management: listener creation, transport enqueue/dequeue, temporary connection aging, deferred requests, and transport destruction.
- **Important symbols:** Class registry (`svc_reg_xprt_class`, `svc_unreg_xprt_class`, `svc_print_xprts`), transport lifecycle (`svc_xprt_init`, `svc_xprt_create`, `svc_xprt_close`, `svc_xprt_destroy_all`, `svc_delete_xprt`), scheduling (`svc_xprt_enqueue`, `svc_xprt_received`, `svc_recv`, `svc_send`), and deferral (`svc_defer`, `svc_revisit`, `svc_deferred_recv`).
- **Execution model:** Transports advertise readiness with `XPT_*` bits; `svc_xprt_enqueue` moves ready transports onto a pool-local lightweight queue; service threads call `svc_recv`, dequeue a transport, receive a request, reserve reply space/slots, and pass the request to `svc_process`.
- **Dependencies/integration:** Bridges service threads from `svc.c` with transport-class implementations (`xpo_create`, `xpo_recvfrom`, `xpo_sendto`, `xpo_accept`, `xpo_free`, etc.), rpcbind cleanup, backchannel state, and cache deferral callbacks.
- **Concurrency/risk points:** Memory barriers around `XPT_BUSY`, slot accounting, and `xpt_reserved` are essential to avoid lost wakeups. Temporary-transport aging mutates live lists under `sv_lock`. Deferred requests transfer ownership of transport context and must be paired with revisit/free paths.
- **Configuration role:** `svc_rpc_per_connection_limit` limits concurrent outstanding RPCs per connection; `svc_conn_age_period` governs temp connection aging.
- **Study notes:** The key mental model is “transport readiness bits + per-pool ready queue + one service thread owns a transport while `XPT_BUSY` is set.”

## `sources/bpf-next/net/sunrpc/svcauth.c`
- **Purpose:** Generic server-side authentication dispatcher plus shared `auth_domain` reference-counted lookup table.
- **Important symbols:** `authtab`, `svc_authenticate`, `svc_set_client`, `svc_authorise`, `svc_auth_register`, `svc_auth_unregister`, `svc_auth_flavor`, `svcauth_map_clnt_to_svc_cred_local`, `auth_domain_lookup`, `auth_domain_find`, `auth_domain_put`.
- **Dispatch model:** The credential flavor is decoded from the request, mapped to `struct auth_ops`, then flavor-specific `accept`, `set_client`, and `release` methods drive the request lifecycle.
- **Dependencies/integration:** Plug-in point for auth modules such as `svcauth_unix` and `svcauth_tls`; service request processing in `svc.c` depends on this for both request validation and response verifier emission.
- **Risk points:** `authtab` uses RCU plus module refs; unregistering/auth release ordering matters. `auth_domain_cleanup` only warns on leftovers at module unload, so leaks are detected but not forcibly repaired.
- **Study notes:** This file is small but central: it defines the contract auth backends must satisfy.

## `sources/bpf-next/net/sunrpc/svcauth_unix.c`
- **Purpose:** Implements AUTH_NULL, AUTH_SYS/UNIX, and AUTH_TLS server auth handling, plus two userland-populated caches: client-address-to-domain and UID-to-supplementary-groups.
- **Important symbols:** `unix_domain_find`, `svcauth_unix_set_client`, `svcauth_null_accept`, `svcauth_tls_accept`, `svcauth_unix_accept`, auth ops tables `svcauth_null`, `svcauth_tls`, `svcauth_unix`, cache constructors/destructors `ip_map_cache_create/destroy` and `unix_gid_cache_create/destroy`.
- **Cache/config role:** `auth.unix.ip` maps service class + client IP to an `auth_domain`; `auth.unix.gid` maps UID to a full `group_info`. Both use the generic SunRPC cache framework and userland upcalls for misses.
- **Dependencies/integration:** Uses per-net cache instances from `sunrpc_net`, `svc_xprt` auth-cache attachment (`XPT_CACHE_AUTH` / `xpt_auth_cache`), user namespace mappings, and transport handshake support for AUTH_TLS.
- **Risk points:** Cache miss/error codes deliberately map to different server actions: `-EAGAIN` -> drop/retry, `-ETIMEDOUT`/shutdown-like conditions -> close transport, `-ENOENT` -> deny. AUTH_TLS only permits procedure 0 and mutates transport state by setting `XPT_HANDSHAKE`.
- **Credential semantics:** AUTH_NULL and AUTH_TLS both map to anonymous creds with empty group lists; AUTH_UNIX decodes UID/GID/groups directly from the request, using the transport credential’s user namespace for ID translation.
- **Study notes:** Read in three chunks: domain/cache infrastructure first, `svcauth_unix_set_client` authorization lookup second, then the three `*_accept` functions for protocol-level credential parsing.
