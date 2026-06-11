# Research: sources/bpf-next/include/keys/request_key_auth-type.h

Source group: `group-003739-be2b1a7b9462`
Grouped report: `Docs/researches/groups/group-003739-be2b1a7b9462_research.md`

## `sources/bpf-next/include/keys/request_key_auth-type.h`
Definition of the request-key authorization token payload. `struct request_key_auth` stores target/destination keys, credentials, callout data, PID, and a small operation string, and `get_request_key_auth()` fetches it from `key->payload.data[0]`. Risks: the payload is RCU-managed and `__randomize_layout`, so users must not depend on field offsets in external tooling.
