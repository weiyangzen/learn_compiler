# Research: sources/bpf-next/net/sunrpc/auth.c

Source group: `group-004143-26991639d40e`
Grouped report: `Docs/researches/groups/group-004143-26991639d40e_research.md`

## `sources/bpf-next/net/sunrpc/auth.c`
- Purpose: core SunRPC client auth framework. It registers auth flavors, creates per-client `rpc_auth` objects, manages credential caches, and dispatches marshal/validate/wrap/unwrap operations through flavor-specific ops tables.
- Important symbols/config:
  - `auth_flavors[]`: RCU-visible registry of `rpc_authops`; built-ins seed `NULL`, `UNIX`, and `TLS`.
  - Module params `auth_hashtable_size` and `auth_max_cred_cachesize`: tune credential-cache hash size and global unused-credential cap.
  - `struct rpc_cred_cache`: per-auth hash table plus spinlock.
  - Global unused-cred LRU: `cred_unused`, `number_cred_unused`, shrinker callbacks.
- Dependencies: `linux/sunrpc/clnt.h`, `gss_api.h`, credential APIs, module loader, shrinker infrastructure, XDR/RPC task/request types.
- Integration role:
  - `rpcauth_register()/unregister()` expose auth modules to the generic layer.
  - `rpcauth_create()` attaches a new auth object to `rpc_clnt`.
  - `rpcauth_lookup_credcache()` is the shared credential-cache path used by concrete auth flavors.
  - `rpcauth_marshcred`, `rpcauth_wrap_req`, `rpcauth_checkverf`, `rpcauth_unwrap_resp` are generic RPC call/reply hooks.
- Risks:
  - Very concurrency-sensitive: hash membership, RCU traversal, refcounts, and LRU state must stay aligned with `RPCAUTH_CRED_*` bits.
  - `pseudoflavor_to_flavor()` collapses unknown large pseudoflavors to `RPC_AUTH_GSS`; callers rely on GSS sub-translation later.
  - Cache pruning assumes the unused list is time-ordered via `cr_expire`.
- Study notes: trace a credential through `rpcauth_lookup_credcache()` -> optional `cr_init` -> `put_rpccred()` -> LRU/prune/destroy to understand ownership rules.
