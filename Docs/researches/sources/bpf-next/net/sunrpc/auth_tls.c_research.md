# Research: sources/bpf-next/net/sunrpc/auth_tls.c

Source group: `group-004144-8ba6f66d7a7f`
Grouped report: `Docs/researches/groups/group-004144-8ba6f66d7a7f_research.md`

## `sources/bpf-next/net/sunrpc/auth_tls.c`
- Purpose: AUTH_TLS client auth flavor used only to probe a server for RPC-over-TLS support.
- Important symbols: `starttls_token`, `tls_probe`, probe RPC procinfo/callbacks, `tls_validate`, singleton `tls_auth`/`tls_cred`.
- Dependencies: generic RPC client machinery; relies on an RPC NULL-like call with custom verifier parsing.
- Integration role: emits an `AUTH_TLS` credential with a NULL verifier and expects a NULL-auth verifier body containing `"STARTTLS"`, using `rpc_authops.ping` for capability probing during client setup.
- Risks: intentionally narrow semantics; `authtls_ops.au_name` is `"NULL"` despite being AUTH_TLS, which is easy to misread; no actual TLS session setup happens here, only support detection.
- Study notes: the probe path is special-cased through `ping`, not normal authenticated traffic.
