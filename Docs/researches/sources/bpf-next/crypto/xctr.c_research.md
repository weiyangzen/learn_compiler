# Research: sources/bpf-next/crypto/xctr.c

Source group: `group-000976-3ac0432afebe`
Grouped report: `Docs/researches/groups/group-000976-3ac0432afebe_research.md`

## `sources/bpf-next/crypto/xctr.c`
- Purpose: XCTR mode implementation for 16-byte block ciphers, intended for HCTR2-style usage.
- Important symbols: `crypto_xctr_crypt_final()`, `crypto_xctr_crypt_segment()`, `crypto_xctr_crypt_inplace()`, shared `crypto_xctr_crypt()`, and template constructor `crypto_xctr_create()`.
- Dependencies/integration: uses `skcipher_alloc_instance_simple()` to wrap a simple cipher backend; requires 16-byte block size and exposes stream-cipher semantics by setting `inst->alg.base.cra_blocksize = 1`.
- Risks: counter is only a 32-bit little-endian word XORed into the IV, so maximum safe stream length is bounded by counter space; no explicit overflow guard is visible. The mode mutates `walk->iv` in place and XORs the counter in/out each iteration, which is correct but easy to break in refactors.
- Study notes: unlike CTR, the counter is XORed with IV instead of added to it. The code special-cases inplace vs separate src/dst to avoid overwrite hazards and extra temporary copies.
