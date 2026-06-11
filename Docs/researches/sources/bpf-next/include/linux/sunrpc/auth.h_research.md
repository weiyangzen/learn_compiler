# Research: sources/bpf-next/include/linux/sunrpc/auth.h

Source group: `group-003816-63aed5bd912f`
Grouped report: `Docs/researches/groups/group-003816-63aed5bd912f_research.md`

## `sources/bpf-next/include/linux/sunrpc/auth.h`
Purpose: declares the client-side RPC authentication framework, credential objects, credential caches, and flavor ops tables. Important symbols/config: `struct auth_cred`, `struct rpc_cred`, `struct rpc_auth`, `struct rpc_authops`, `struct rpc_credops`, flags such as `RPCAUTH_LOOKUP_*`, and built-in ops declarations for UNIX/NULL/TLS. Dependencies/integration: tightly coupled to `sched.h`, `msg_prot.h`, `xdr.h`, Linux creds, refcounting, and RCU; authentication objects plug into RPC task marshaling/validation/wrap flows. Risks/study notes: refcount and cache lifetime rules are central; auth flavor callbacks must be coherent across create/lookup/marshal/validate/unwrap; slack/verifier sizing directly affects wire-buffer reservations.
