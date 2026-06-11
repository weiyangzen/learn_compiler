# Research: sources/bpf-next/crypto/rsassa-pkcs1.c

Source group: `group-000973-646696b157fc`
Grouped report: `Docs/researches/groups/group-000973-646696b157fc_research.md`

## `sources/bpf-next/crypto/rsassa-pkcs1.c`
Purpose: signature-template implementation for RSASSA-PKCS1-v1_5 with optional hash-prefix selection. Important symbols: static `hash_prefix_*` DER prefixes, `rsassa_pkcs1_find_hash_prefix()`, `rsassa_pkcs1_sign()` which EMSA-encodes then calls RSA private op via `crypto_akcipher_sync_decrypt()`, and `rsassa_pkcs1_verify()` which performs raw RSA public op then verifies padding/prefix/digest. Dependencies: child RSA akcipher, `crypto_sig` template infrastructure, sync wait helpers, and named hash selection from template attributes. Integration role: registers `pkcs1(rsa,<hash>)` signature algorithms layered over raw RSA. Risks/study notes: digest comparison uses plain `memcmp()` rather than constant-time compare; `none` hash mode intentionally permits prefix-free legacy protocols.
