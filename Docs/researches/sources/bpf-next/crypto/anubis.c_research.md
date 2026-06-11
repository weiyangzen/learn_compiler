# Research: sources/bpf-next/crypto/anubis.c

Source group: `group-000969-c12752b6497d`
Grouped report: `Docs/researches/groups/group-000969-c12752b6497d_research.md`

## `sources/bpf-next/crypto/anubis.c`
- Purpose: generic Linux Crypto API implementation of the Anubis 128-bit block cipher, including key schedule generation, encrypt/decrypt, and module registration under `"anubis"` / `"anubis-generic"`.
- Important symbols: `struct anubis_ctx` stores key length, round count, and both forward (`E`) and inverse (`D`) round keys; `T0`-`T5` and `rc[]` are the precomputed substitution/mix and round-constant tables; `anubis_setkey()` accepts only 16/20/24/28/32/36/40-byte keys and derives `R = 8 + N`.
- Dependencies/integration: uses classic `struct crypto_alg` cipher hooks from `<crypto/algapi.h>` and endian-safe accessors from `<linux/unaligned.h>`; `anubis_encrypt()` / `anubis_decrypt()` are thin wrappers over shared `anubis_crypt()`.
- Risks: table-driven lookups on secret-derived indices are typically timing/cache side-channel sensitive on shared CPUs; this file exposes no built-in self-test vectors; decryption correctness depends on the inverse schedule transform in `anubis_setkey()`.
- Study notes: the implementation is structured as “derive forward keys, derive inverse keys, then run identical round function with different key arrays”; the last round masks table outputs to suppress the final linear layer, matching SPN-style cipher structure.
