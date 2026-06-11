# Research: sources/bpf-next/crypto/asymmetric_keys/public_key.c

Source group: `group-000969-c12752b6497d`
Grouped report: `Docs/researches/groups/group-000969-c12752b6497d_research.md`

## `sources/bpf-next/crypto/asymmetric_keys/public_key.c`
- Purpose: software asymmetric-key subtype implementation that adapts stored `struct public_key` material into kernel `crypto_sig` / `crypto_akcipher` operations.
- Important symbols: `software_key_determine_akcipher()` is the main policy router from `(pkey_algo, encoding, hash_algo, op)` to a concrete algorithm name and “signature vs raw akcipher” mode; `software_key_query()` reports supported operations and sizes; `software_key_eds_op()` executes encrypt/decrypt/sign; `public_key_verify_signature()` verifies signatures directly from a `struct public_key`.
- Dependencies/integration: uses kernel crypto frontends `crypto_alloc_sig()` and `crypto_alloc_akcipher()`; exported as `public_key_subtype` for the asymmetric key type.
- Risks: compatibility is string-driven and strict, so mismatched encodings/hash names fail early; the packed key buffer appends `algo` and `paramlen` after raw key bytes, so provider implementations must agree on this format; private keys are permitted for sign/decrypt paths.
- Study notes: RSA is special-cased for both `pkcs1(...)` signature mode and `pkcs1pad(...)` encryption/decryption mode; ECDSA/ECRDSA/ML-DSA use narrower encoding/hash combinations.
