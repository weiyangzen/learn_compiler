# Research: sources/bpf-next/crypto/asymmetric_keys/signature.c

Source group: `group-000969-c12752b6497d`
Grouped report: `Docs/researches/groups/group-000969-c12752b6497d_research.md`

## `sources/bpf-next/crypto/asymmetric_keys/signature.c`
- Purpose: common asymmetric-signature wrapper helpers around subtype methods plus cleanup for `struct public_key_signature`.
- Important symbols: `public_key_signature_free()` frees auth IDs, signature bytes, and optionally message digest; `query_asymmetric_key()` and `verify_signature()` dispatch through `struct asymmetric_key_subtype` after basic key-type validation.
- Dependencies/integration: shared by higher-level trust/verification code and subtype implementations.
- Risks: callers must respect `sig->m_free` ownership semantics; all operations hard-fail if the key is not of type `"asymmetric"` or has no subtype payload.
- Study notes: this file is intentionally thin; most crypto semantics live in `public_key.c`.
