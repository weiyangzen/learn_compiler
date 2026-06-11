# Research: sources/bpf-next/net/sunrpc/auth_null.c

Source group: `group-004144-8ba6f66d7a7f`
Grouped report: `Docs/researches/groups/group-004144-8ba6f66d7a7f_research.md`

## `sources/bpf-next/net/sunrpc/auth_null.c`
- Purpose: AUTH_NULL client auth flavor implementation.
- Important symbols: singleton `null_auth` and `null_cred`; ops tables `authnull_ops` and `null_credops`; marshalling/validation helpers `nul_marshal`, `nul_validate`.
- Dependencies: generic RPC client auth framework and XDR helpers.
- Integration role: provides the simplest possible auth flavor for RPC calls and verifier validation, and is also used by higher-level probe-like paths that need null credentials.
- Risks: effectively global singleton state, so behavior is intentionally static; validation only checks for a NULL verifier and no payload.
- Study notes: good baseline for comparing richer auth flavors. The marshal path writes `AUTH_NULL` credential and verifier as four XDR words.
