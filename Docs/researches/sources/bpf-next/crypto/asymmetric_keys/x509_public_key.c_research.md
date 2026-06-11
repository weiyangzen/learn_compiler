# Research: sources/bpf-next/crypto/asymmetric_keys/x509_public_key.c

Source group: `group-000969-c12752b6497d`
Grouped report: `Docs/researches/groups/group-000969-c12752b6497d_research.md`

## `sources/bpf-next/crypto/asymmetric_keys/x509_public_key.c`
- Purpose: converts parsed X.509 certificates into asymmetric-key payloads and computes/validates certificate signature parameters, including blacklist and self-signed detection.
- Important symbols: `x509_get_sig_params()` hashes the TBS portion, checks blacklist status, copies raw signature bytes, and either hashes TBS or passes raw TBS through for algorithms with integrated hashing; `x509_check_for_self_signed()` compares subject/issuer, checks AKID consistency, and verifies self-signatures when possible; `x509_key_preparse()` builds the final key payload, IDs, and description string.
- Dependencies/integration: exports an `asymmetric_key_parser` named `"x509"` and uses `public_key_subtype`; blacklist checking depends on `is_hash_blacklisted()`.
- Risks: unsupported signature algorithms are tolerated by marking `unsupported_sig` rather than failing parse, which shifts failure later to verification/trust paths; self-signed detection blends name equality, AKID checks, and signature verification.
- Study notes: the generated key description is `"<subject>: <serial-or-skid-hex>"`, and `kids->id[2]` is built from raw subject bytes for distinguished-name lookup.
