# Research: sources/bpf-next/net/sctp/auth.c

Source group: `group-004135-077bdf147ee9`
Grouped report: `Docs/researches/groups/group-004135-077bdf147ee9_research.md`

## `sources/bpf-next/net/sctp/auth.c`
Purpose: implements SCTP-AUTH support: HMAC capability tables, shared key storage, association secret derivation, AUTH-chunk MAC calculation, and endpoint/association key management APIs.

Important symbols/configuration:
- `sctp_hmac_list[]` encodes supported IDs and digest sizes; only SHA-1 and SHA-256 are usable here.
- `struct sctp_auth_bytes` and `struct sctp_shared_key` are refcounted key containers.
- `sctp_auth_make_*_vector()` and `sctp_auth_asoc_create_secret()` implement RFC-style association secret derivation from endpoint shared key plus local/peer RANDOM+CHUNKS+HMAC vectors.
- `sctp_auth_asoc_init_active_key()` installs the derived association key and retrofits queued chunks requiring AUTH.
- `sctp_auth_calculate_hmac()` computes AUTH chunk MAC over the AUTH header/body and following chunks.
- Endpoint/association management API: `sctp_auth_set_key()`, `sctp_auth_set_active_key()`, `sctp_auth_del_key_id()`, `sctp_auth_deact_key_id()`, `sctp_auth_init()/free()`.

Dependencies:
- Kernel crypto SHA1/SHA256 helpers, SCTP auth/chunk/event structures, list/refcount utilities.

Integration role:
- Consumed during endpoint/association setup and during send/receive path checks for authenticated chunk types.
- Kconfig-selected crypto dependencies map directly to this file.

Risks:
- Key lifetime is subtle: shared keys are refcounted and association secrets may be derived transiently for non-active key IDs.
- HMAC ID validation is table-driven; unsupported IDs must be filtered carefully.
- `sctp_auth_compare_vectors()` follows RFC numeric comparison semantics, not simple length/lexicographic comparison.

Study notes:
- Distinguish:
  - endpoint shared keys
  - association shared secret
  - negotiated/default HMAC algorithm
  - per-chunk AUTH requirement checks (`send_cid` vs `recv_cid`)
