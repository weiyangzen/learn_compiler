# Research: sources/bpf-next/net/sunrpc/auth_gss/auth_gss.c

Source group: `group-004143-26991639d40e`
Grouped report: `Docs/researches/groups/group-004143-26991639d40e_research.md`

## `sources/bpf-next/net/sunrpc/auth_gss/auth_gss.c`
- Purpose: RPCSEC_GSS client auth implementation. It creates/auth-caches GSS auth objects, drives user-space upcalls for contexts, manages GSS credentials, and wraps/unwraps RPC payloads.
- Important symbols/config:
  - `authgss_ops`, `gss_credops`, `gss_nullops`: flavor and credential vtables plugged into `auth.c`.
  - `struct gss_auth`: extends `rpc_auth` with mechanism, service, netns, upcall pipes, target principal.
  - `struct gss_upcall_msg`: in-kernel representation of an outstanding pipefs upcall/downcall exchange.
  - Module params `expired_cred_retry_delay` and `key_expire_timeo`.
  - `gss_auth_hash_table`: deduplicates auth objects by client/flavor/target.
- Dependencies: generic auth layer, GSS API/mech switch, rpc_pipefs, per-net `sunrpc_net`, RPC task scheduler/wait queues, XDR, tracepoints.
- Integration role:
  - Registers `RPC_AUTH_GSS` via `rpcauth_register()`.
  - Uses `gss_mech_*` helpers to map pseudoflavors and import contexts.
  - Bridges kernel RPC tasks to user-space `gssd` through versioned upcall pipes (`gssd` and legacy mech-named pipe).
  - Implements all per-credential request/reply hooks used by the core auth layer.
- Risks:
  - Heavy lock/refcount/RCU interaction around `gc_ctx`, upcall queues, and hashed shared auth objects.
  - Pipe-version negotiation is global per-net and can transiently return `-EAGAIN`; call sites must retry correctly.
  - Request wrapping paths depend on buffer slack assumptions and sequence-number window handling.
  - Negative credential caching (`RPCAUTH_CRED_NEGATIVE`) intentionally suppresses retries for a timeout window.
- Study notes:
  - Follow auth creation: `gss_create()` -> shared auth hash -> `gss_create_new()`.
  - Follow context acquisition: `gss_create_cred()` -> `gss_cred_init()`/`gss_refresh_upcall()` -> downcall -> `gss_cred_set_ctx()`.
  - The privacy/integrity behavior ultimately delegates to mech-specific `gss_wrap/gss_unwrap/get_mic/verify_mic`.
