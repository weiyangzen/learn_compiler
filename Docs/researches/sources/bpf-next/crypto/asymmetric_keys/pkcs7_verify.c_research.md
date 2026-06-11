# Research: sources/bpf-next/crypto/asymmetric_keys/pkcs7_verify.c

Source group: `group-000969-c12752b6497d`
Grouped report: `Docs/researches/groups/group-000969-c12752b6497d_research.md`

## `sources/bpf-next/crypto/asymmetric_keys/pkcs7_verify.c`
- Purpose: performs internal PKCS#7 signature verification, including digest computation, signer certificate lookup, certificate-chain checking inside the message, detached-data support, and usage-specific policy checks.
- Important symbols: `pkcs7_digest()` hashes either content data or authenticated attributes, with special handling for algorithms where the signature primitive consumes raw data (`algo_takes_data`); `pkcs7_find_key()` binds signer info to a cert in the embedded cert list; `pkcs7_verify_sig_chain()` validates the internal X.509 chain; `pkcs7_verify()` enforces usage rules for module, firmware, kexec PE, unspecified, and BPF signatures.
- Dependencies/integration: uses `crypto_shash`, `public_key_verify_signature()`, `asymmetric_key_id_same()`, and the parsed structures from `pkcs7_parser.h`.
- Risks: several rejection paths are policy-driven rather than syntax-driven, e.g. module signatures with authattrs, firmware signatures without authattrs, or blacklist propagation; detached data must be supplied before verification when content is absent.
- Study notes: the split between `pkcs7_verify()` and `pkcs7_validate_trust()` is important: first check cryptographic/internal consistency, then check external trust roots.
