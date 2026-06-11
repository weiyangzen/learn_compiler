# Research: sources/bpf-next/net/sunrpc/auth_unix.c

Source group: `group-004144-8ba6f66d7a7f`
Grouped report: `Docs/researches/groups/group-004144-8ba6f66d7a7f_research.md`

## `sources/bpf-next/net/sunrpc/auth_unix.c`
- Purpose: AUTH_UNIX client auth flavor implementation.
- Important symbols: singleton `unix_auth`, mempool-backed credential allocation via `unix_pool`, per-cred ops `unix_credops`, marshalling routine `unx_marshal`.
- Dependencies: RPC auth framework, task GFP policy, user namespace ID munging, group info APIs.
- Integration role: builds AUTH_UNIX credentials from the calling task’s `cred`, including host name, uid/gid, and up to `UNX_NGROUPS` supplementary groups; verifier handling is generic/null-like.
- Risks: credential matching truncates supplementary groups to `UNX_NGROUPS`; marshaling depends on the client’s user namespace mapping; async lookup falls back to mempool allocation, so lifecycle correctness matters.
- Study notes: unlike AUTH_NULL/TLS, creds are allocated per caller context and freed via RCU callback after `put_cred`.
