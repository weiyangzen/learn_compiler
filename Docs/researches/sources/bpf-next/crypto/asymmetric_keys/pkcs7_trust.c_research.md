# Research: sources/bpf-next/crypto/asymmetric_keys/pkcs7_trust.c

Source group: `group-000969-c12752b6497d`
Grouped report: `Docs/researches/groups/group-000969-c12752b6497d_research.md`

## `sources/bpf-next/crypto/asymmetric_keys/pkcs7_trust.c`
- Purpose: validates whether a parsed PKCS#7 message chains back to a trusted keyring.
- Important symbols: `pkcs7_validate_trust_one()` walks from the signer's X.509 cert up its `signer` chain, trying trusted-keyring matches on certificate IDs, then root auth IDs, then direct signer auth IDs; `pkcs7_validate_trust()` aggregates results across all signer infos with priority ordering.
- Dependencies/integration: uses `find_asymmetric_key()` plus `verify_signature()` over either intermediate cert signatures or direct signer signatures; consumes chain information built earlier in parsing/verification.
- Risks: return-value policy is nuanced: `-EKEYREJECTED` outranks success/fallback, `-ENOPKG` is cached only if no trusted chain succeeded, and cycles are handled indirectly via `seen`/`verified` flags on X.509 objects.
- Study notes: this file does trust anchoring only; it assumes the PKCS#7 object is already internally verified.
