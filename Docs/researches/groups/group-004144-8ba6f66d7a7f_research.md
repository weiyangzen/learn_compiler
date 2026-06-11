## `sources/bpf-next/net/sunrpc/auth_gss/gss_rpc_xdr.c`
- Purpose: kernel-side XDR encoder/decoder for the GSS proxy upcall path, mainly `accept_sec_context` request/response marshalling.
- Important symbols: low-level helpers `gssx_enc_bool`, `gssx_dec_buffer`, `gssx_enc_name`, `gssx_dec_ctx`; top-level entry points `gssx_enc_accept_sec_context` and `gssx_dec_accept_sec_context`.
- Dependencies: SUNRPC XDR stream helpers (`xdr_reserve_space`, `xdr_inline_decode`, `xdr_write_pages`, `xdr_inline_pages`), kernel allocators, `svc_cred`/group handling, and constants from `gss_rpc_xdr.h`.
- Integration role: bridges kernel RPCSEC_GSS server code to userspace gss-proxy by converting kernel structs into the on-wire GSSX/XDR representation and back, including page-backed input/output tokens.
- Risks: several “dummy consume” decoders ignore nested return codes (`dummy_dec_opt_array`, `dummy_dec_nameattr_array`); `gssx_enc_call_ctx` writes `*p` without checking `xdr_reserve_space` for NULL; first option encode error there can be overwritten by the second; memory ownership is asymmetric and tightly coupled to callers.
- Study notes: this code intentionally supports only a narrow subset of the protocol. Many fields are encoded/decoded as empty placeholders, and only the `linux_creds_v1` option is interpreted from option arrays.

## `sources/bpf-next/net/sunrpc/auth_gss/gss_rpc_xdr.h`
- Purpose: local protocol description for the kernel’s limited GSSX RPC/XDR implementation.
- Important symbols/config: string constants `LUCID_OPTION`, `LUCID_VALUE`, `CREDS_OPTION`, `CREDS_VALUE`; struct families `gssx_status`, `gssx_ctx`, `gssx_cred`, `gssx_arg_accept_sec_context`, `gssx_res_accept_sec_context`; many unimplemented call hooks are defined as `NULL`.
- Dependencies: SUNRPC core headers for XDR, client, and socket transport types.
- Integration role: shared ABI contract between the XDR codec and the GSS proxy upcall logic; size macros such as `GSSX_ARG_accept_sec_context_sz` and `GSSX_RES_accept_sec_context_sz` appear intended for request/reply buffer sizing.
- Risks: many size constants are explicitly “somewhat arbitrary”; if protocol fields or max token sizes evolve, these macros can drift from reality; unsupported RPCs are compile-time stubbed rather than partially implemented.
- Study notes: this header models only the pieces the kernel consumes today, not the full GSSX protocol surface.

## `sources/bpf-next/net/sunrpc/auth_gss/svcauth_gss.c`
- Purpose: server-side RPCSEC_GSS authentication and data protection implementation for SUNRPC.
- Important symbols: init cache `struct rsi`, established-context cache `struct rsc`, sequence window checker `gss_check_seq_num`, request entry `svcauth_gss_accept`, reply cleanup/wrap path `svcauth_gss_release`, legacy init path `svcauth_gss_legacy_init`, gss-proxy path `svcauth_gss_proxy_init`.
- Dependencies: SUNRPC auth/cache infrastructure, GSS mech APIs (`gss_verify_mic`, `gss_wrap`, `gss_import_sec_context`), userspace upcall helpers, procfs, tracepoints, and per-netns state in `sunrpc_net`.
- Integration role: this is the server auth engine. It parses RPCSEC_GSS creds/verifiers, manages context establishment via caches or gss-proxy, unwraps protected request bodies, maps contexts to `svc_cred`, and wraps/verifies replies.
- Risks: heavy lifetime complexity around cache entries, RCU, group info, and mech contexts; two init modes must stay behaviorally aligned; sequence-window logic is security-critical; procfs `use-gss-proxy` state is one-way once fixed from `-1`.
- Study notes: the file is organized around three planes: cache population (`rsi`/`rsc`), context-init handshake, and steady-state data-path protection (`NONE`/`INTEGRITY`/`PRIVACY`). Following `svcauth_gss_accept` is the quickest way to understand control flow.

## `sources/bpf-next/net/sunrpc/auth_gss/trace.c`
- Purpose: compilation unit that instantiates RPCGSS tracepoints.
- Important symbols: `#define CREATE_TRACE_POINTS` before including `<trace/events/rpcgss.h>`.
- Dependencies: SUNRPC client/server headers plus the trace event definition header.
- Integration role: required so the tracepoint definitions referenced throughout RPCSEC_GSS code produce actual tracepoint objects once.
- Risks: minimal logic here; correctness depends on matching the trace event header contract.
- Study notes: this file exists only to materialize tracepoints, not to add behavior.

## `sources/bpf-next/net/sunrpc/auth_null.c`
- Purpose: AUTH_NULL client auth flavor implementation.
- Important symbols: singleton `null_auth` and `null_cred`; ops tables `authnull_ops` and `null_credops`; marshalling/validation helpers `nul_marshal`, `nul_validate`.
- Dependencies: generic RPC client auth framework and XDR helpers.
- Integration role: provides the simplest possible auth flavor for RPC calls and verifier validation, and is also used by higher-level probe-like paths that need null credentials.
- Risks: effectively global singleton state, so behavior is intentionally static; validation only checks for a NULL verifier and no payload.
- Study notes: good baseline for comparing richer auth flavors. The marshal path writes `AUTH_NULL` credential and verifier as four XDR words.

## `sources/bpf-next/net/sunrpc/auth_tls.c`
- Purpose: AUTH_TLS client auth flavor used only to probe a server for RPC-over-TLS support.
- Important symbols: `starttls_token`, `tls_probe`, probe RPC procinfo/callbacks, `tls_validate`, singleton `tls_auth`/`tls_cred`.
- Dependencies: generic RPC client machinery; relies on an RPC NULL-like call with custom verifier parsing.
- Integration role: emits an `AUTH_TLS` credential with a NULL verifier and expects a NULL-auth verifier body containing `"STARTTLS"`, using `rpc_authops.ping` for capability probing during client setup.
- Risks: intentionally narrow semantics; `authtls_ops.au_name` is `"NULL"` despite being AUTH_TLS, which is easy to misread; no actual TLS session setup happens here, only support detection.
- Study notes: the probe path is special-cased through `ping`, not normal authenticated traffic.

## `sources/bpf-next/net/sunrpc/auth_unix.c`
- Purpose: AUTH_UNIX client auth flavor implementation.
- Important symbols: singleton `unix_auth`, mempool-backed credential allocation via `unix_pool`, per-cred ops `unix_credops`, marshalling routine `unx_marshal`.
- Dependencies: RPC auth framework, task GFP policy, user namespace ID munging, group info APIs.
- Integration role: builds AUTH_UNIX credentials from the calling task’s `cred`, including host name, uid/gid, and up to `UNX_NGROUPS` supplementary groups; verifier handling is generic/null-like.
- Risks: credential matching truncates supplementary groups to `UNX_NGROUPS`; marshaling depends on the client’s user namespace mapping; async lookup falls back to mempool allocation, so lifecycle correctness matters.
- Study notes: unlike AUTH_NULL/TLS, creds are allocated per caller context and freed via RCU callback after `put_cred`.

## `sources/bpf-next/net/sunrpc/backchannel_rqst.c`
- Purpose: backchannel request preallocation, lookup, reuse, and teardown for RPC callback handling.
- Important symbols/config: `BC_MAX_SLOTS`, `xprt_setup_bc`, `xprt_destroy_bc`, `xprt_lookup_bc_request`, `xprt_complete_bc_request`, `xprt_free_bc_rqst`.
- Dependencies: `rpc_xprt`, `rpc_rqst`, XDR buffer helpers, service wakeup helpers, and transport-specific backchannel ops.
- Integration role: manages a transport-local pool of page-backed `rpc_rqst` objects used for incoming callback requests, including dynamic top-up under demand and safe requeue/free on session changes.
- Risks: fixed PAGE_SIZE send/receive buffers constrain callback payload sizing; slot accounting (`bc_alloc_count`, `bc_alloc_max`, `bc_slot_count`) is concurrency-sensitive; freeing vs requeueing depends on session lifetime and `connect_cookie`.
- Study notes: the main split is “generic wrappers” (`xprt_setup_backchannel`, `xprt_destroy_backchannel`, `xprt_free_bc_request`) versus the default implementation (`xprt_setup_bc`, `xprt_destroy_bc`, `xprt_free_bc_rqst`).

## `sources/bpf-next/net/sunrpc/cache.c`
- Purpose: generic SUNRPC cache framework used by auth-related caches and userspace upcall channels.
- Important symbols: `sunrpc_cache_lookup_rcu`, `sunrpc_cache_update`, `cache_check[_rcu]`, deferred-request machinery, `/proc` and pipefs channel plumbing, text helpers `qword_add`, `qword_addhex`, `qword_get`.
- Dependencies: procfs, rpc_pipe_fs, workqueues, RCU, tracing, and per-cache callbacks supplied through `struct cache_detail`.
- Integration role: provides hash-table cache storage, validity/expiry tracking, request deferral, userspace upcall/downcall transport, seqfile exposure, and periodic cleaning. Files like `svcauth_gss.c` plug custom cache types into this layer.
- Risks: subtle synchronization between validity bits, expiry, deferred waiters, and queue readers; upcall payloads are capped to one page; request deferral is globally capped and may randomly discard old/new deferrals under pressure.
- Study notes: mentally split it into four subsystems: cache entry lifecycle, deferred request wakeup, userspace channel I/O, and procfs/pipefs registration.

## `sources/bpf-next/net/sunrpc/clnt.c`
- Purpose: core high-level RPC client engine and finite-state-machine for requests.
- Important symbols: client creation/cloning (`rpc_create`, `rpc_clone_client`, `rpc_switch_client_transport`), task runners (`rpc_run_task`, `rpc_call_sync`, `rpc_call_async`), FSM states (`call_start` through `call_decode`), transport iteration helpers, and reply-page preparation.
- Dependencies: transports, auth framework, pipefs/sysfs/debugfs integration, networking helpers, tracepoints, backchannel support, and RPC scheduling/task infrastructure.
- Integration role: this is the central client orchestration layer. It creates clients/transports, manages per-client transport sets, binds/authenticates/transmits RPCs, handles retries/timeouts, decodes replies, and integrates optional features like backchannel and transport trunking.
- Risks: state machine complexity is high, especially around retransmit, credential refresh, verifier failure, and transport replacement; reference management spans `rpc_clnt`, `rpc_xprt`, tasks, and auth objects; many paths intentionally retry after protocol/auth errors.
- Study notes: the numbered `call_*` functions are the core execution model. Following `rpc_run_task -> call_start -> ... -> call_decode` gives the clearest overview.

## `sources/bpf-next/net/sunrpc/debugfs.c`
- Purpose: debugfs exposure for SUNRPC clients, transports, task lists, and optional fault injection controls.
- Important symbols: per-client `tasks` seqfile, per-transport `info` seqfile, registration helpers `rpc_clnt_debugfs_register` / `rpc_xprt_debugfs_register`, and `fail_sunrpc` debug knobs when enabled.
- Dependencies: debugfs, seq_file, RPC client/transport internals, and `fail.h`.
- Integration role: creates `/sys/kernel/debug/sunrpc/...` views that let developers inspect live task queues, transport identity/state, and fault-injection toggles.
- Risks: debug paths directly inspect live client/transport internals, so they depend on refcount/locking discipline being correct; output is diagnostic, not stable ABI.
- Study notes: useful companion to `clnt.c` and cache code when studying runtime behavior, especially task state and selected fault injection.

## `sources/bpf-next/net/sunrpc/fail.h`
- Purpose: declaration point for SUNRPC fault-injection attributes.
- Important symbols/config: `struct fail_sunrpc_attr` with booleans `ignore_client_disconnect`, `ignore_server_disconnect`, `ignore_cache_wait`; exported `fail_sunrpc`.
- Dependencies: only active when `CONFIG_FAULT_INJECTION` is enabled.
- Integration role: shared header used by debug/failure-path code to gate test-only behavior.
- Risks: no runtime logic here, but call sites that consult these flags can significantly change timeout/disconnect/cache-wait behavior under test.
- Study notes: this is a narrow support header, not a general configuration interface.

## `sources/bpf-next/net/sunrpc/netns.h`
- Purpose: per-network-namespace state definition for SUNRPC.
- Important symbols: `struct sunrpc_net` fields for proc entries, cache pointers (`ip_map_cache`, `unix_gid_cache`, `rsc_cache`, `rsi_cache`), pipefs/gssd/gss-proxy state, client registry, rpcbind state, and proc toggles like `use_gssp_proc`.
- Dependencies: net namespace infrastructure and forward declarations for cache types.
- Integration role: shared glue object that lets subsystems like GSS auth, cache registration, pipefs, and client management keep per-netns state without globals.
- Risks: many subsystems depend on correct initialization and teardown ordering of this struct’s members; the header alone shows a broad ownership surface.
- Study notes: when tracing cross-file interactions, `sunrpc_net` is the main rendezvous object for “global within a netns” SUNRPC state.
