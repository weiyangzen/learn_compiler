# Research: sources/bpf-next/crypto/ecb.c

Source group: `group-000971-9686189d5257`
Grouped report: `Docs/researches/groups/group-000971-9686189d5257_research.md`

## `sources/bpf-next/crypto/ecb.c`
- Purpose: registers the `ecb` template for both modern lskcipher children and fallback plain cipher children.
- Important symbols/configuration: `crypto_ecb_crypt()` runs blockwise encrypt/decrypt and returns `-EINVAL` only on a final partial block; `crypto_ecb_create()` prefers `lskcipher_alloc_instance_simple()` and falls back to `crypto_ecb_create2()` which manually wraps `struct crypto_cipher *`; ECB explicitly forces `ivsize = 0`.
- Dependencies/integration: uses lskcipher template helpers, cipher spawns, and instance registration; dual-path creation bridges old single-block cipher algorithms into the lskcipher interface.
- Risks/study notes: partial data is tolerated only until the caller marks `CRYPTO_LSKCIPHER_FLAG_FINAL`; creation rejects child lskciphers that already require an IV; useful study case for how the crypto layer adapts older cipher APIs into newer skcipher/lskcipher templates.
