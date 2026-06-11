# Research: sources/bpf-next/include/net/sctp/auth.h

Source group: `group-003839-8d41b4e9994c`
Grouped report: `Docs/researches/groups/group-003839-8d41b4e9994c_research.md`

## `sources/bpf-next/include/net/sctp/auth.h`
- Purpose: SCTP authentication definitions for shared keys, HMAC metadata, and auth-related association/endpoint APIs.
- Important symbols: `struct sctp_hmac`, `struct sctp_auth_bytes`, `struct sctp_shared_key`, `sctp_auth_key_hold()`, and the `sctp_auth_*` API set for key management, HMAC selection, chunk auth checks, and active-key control.
- Dependencies/integration: depends on SCTP core types (`sctp_endpoint`, `sctp_association`) plus Linux refcount/list infrastructure; used by association setup, chunk generation, and socket options.
- Risks: key material is refcounted and shared across endpoint/association scope; active/deactivated key IDs and per-association copies must stay coherent. Auth policy is split across endpoint defaults and peer-negotiated state.
- Study notes: this header defines the ownership model more than the crypto implementation; `sctp_auth_bytes` is the reusable key blob, `sctp_shared_key` adds ID/lifecycle metadata.
