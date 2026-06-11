# Research: sources/bpf-next/crypto/fcrypt.c

Source group: `group-000972-f8757d00ae73`
Grouped report: `Docs/researches/groups/group-000972-f8757d00ae73_research.md`

## `sources/bpf-next/crypto/fcrypt.c`
- Purpose: registers the legacy `fcrypt` 64-bit block cipher (`crypto_alg fcrypt_alg`) with 8-byte keys and 8-byte blocks. The implementation is a 16-round Feistel network driven by four fixed S-box tables and a per-round 32-bit schedule in `struct fcrypt_ctx`.
- Important symbols: `F_ENCRYPT` does the round function by XORing S-box lookups derived from `sched ^ R`; `fcrypt_encrypt()` and `fcrypt_decrypt()` are fully unrolled; `fcrypt_setkey()` strips parity bits from each of 8 key bytes, packs 56 effective bits, and rotates by 11 bits per round using `ror56`/`ror56_64`.
- Dependencies/integration: uses the kernel cipher API via `crypto_tfm`, `crypto_register_alg()`, and big-endian helpers (`cpu_to_be32`, `__be32`). The implementation is self-contained aside from registration plumbing.
- Risks/study notes: key length is fixed but `fcrypt_setkey()` does not validate `keylen` itself, so correctness depends on crypto API enforcement. The round schedule and S-box layout are the core study targets; the code is optimized for simplicity/unrolling rather than maintainability.
