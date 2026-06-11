# Research: sources/bpf-next/net/sunrpc/auth_gss/svcauth_gss.c

Source group: `group-004144-8ba6f66d7a7f`
Grouped report: `Docs/researches/groups/group-004144-8ba6f66d7a7f_research.md`

## `sources/bpf-next/net/sunrpc/auth_gss/svcauth_gss.c`
- Purpose: server-side RPCSEC_GSS authentication and data protection implementation for SUNRPC.
- Important symbols: init cache `struct rsi`, established-context cache `struct rsc`, sequence window checker `gss_check_seq_num`, request entry `svcauth_gss_accept`, reply cleanup/wrap path `svcauth_gss_release`, legacy init path `svcauth_gss_legacy_init`, gss-proxy path `svcauth_gss_proxy_init`.
- Dependencies: SUNRPC auth/cache infrastructure, GSS mech APIs (`gss_verify_mic`, `gss_wrap`, `gss_import_sec_context`), userspace upcall helpers, procfs, tracepoints, and per-netns state in `sunrpc_net`.
- Integration role: this is the server auth engine. It parses RPCSEC_GSS creds/verifiers, manages context establishment via caches or gss-proxy, unwraps protected request bodies, maps contexts to `svc_cred`, and wraps/verifies replies.
- Risks: heavy lifetime complexity around cache entries, RCU, group info, and mech contexts; two init modes must stay behaviorally aligned; sequence-window logic is security-critical; procfs `use-gss-proxy` state is one-way once fixed from `-1`.
- Study notes: the file is organized around three planes: cache population (`rsi`/`rsc`), context-init handshake, and steady-state data-path protection (`NONE`/`INTEGRITY`/`PRIVACY`). Following `svcauth_gss_accept` is the quickest way to understand control flow.
