# Research: sources/bpf-next/crypto/akcipher.c

Source group: `group-000968-168301b0aeb6`
Grouped report: `Docs/researches/groups/group-000968-168301b0aeb6_research.md`

## `sources/bpf-next/crypto/akcipher.c`
Core frontend for asymmetric ciphers (`akcipher`). It provides type registration/allocation plus a synchronous convenience layer that wraps the async request API using an internal request buffer and wait object.

Important symbols: `crypto_akcipher_type`, `crypto_alloc_akcipher()`, `crypto_register_akcipher()`, `crypto_akcipher_sync_encrypt()`, `crypto_akcipher_sync_decrypt()`, and helper `crypto_akcipher_sync_prep()/post()`.

Dependencies include `crypto/internal/akcipher.h`, scatterlists, cryptouser hooks, and generic instance registration. Algorithms missing methods get default `-ENOSYS` stubs for encrypt/decrypt/private-key setting.

Risks/study notes: the type’s `maskset` uses `CRYPTO_ALG_TYPE_AHASH_MASK`, which is a visible oddity and worth cross-checking against headers before modifying this area. The sync helper copies input into a single temporary SG buffer sized to `max(slen,dlen)`, so buffer sizing and overflow checks matter.
