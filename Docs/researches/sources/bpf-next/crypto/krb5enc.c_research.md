# Research: sources/bpf-next/crypto/krb5enc.c

Source group: `group-000973-646696b157fc`
Grouped report: `Docs/researches/groups/group-000973-646696b157fc_research.md`

## `sources/bpf-next/crypto/krb5enc.c`
Purpose: AEAD template implementing the Kerberos RFC3961 “encrypt-then-checksum” composition from a skcipher plus ahash. Important symbols: `crypto_krb5enc_extractkeys()` parses the authenc key blob, `krb5enc_{encrypt,decrypt}` orchestrate checksum and cipher steps, and `krb5enc_create()` instantiates `krb5enc(auth,cipher)` algorithms. Dependencies: internal AEAD/hash/skcipher APIs, `scatterwalk_ffwd()`, `crypto_authenc_key_param`, and template registration. Integration role: exposes a compositional AEAD used by higher-level Kerberos code rather than a standalone primitive. Risks/study notes: checksum verification is performed after decryption, so callers must treat plaintext as untrusted until success; async paths reuse a request-local tail area for both hash buffers and subrequests, making request-size computation critical.
