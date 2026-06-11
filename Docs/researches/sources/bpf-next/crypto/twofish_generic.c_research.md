# Research: sources/bpf-next/crypto/twofish_generic.c

Source group: `group-000976-3ac0432afebe`
Grouped report: `Docs/researches/groups/group-000976-3ac0432afebe_research.md`

## `sources/bpf-next/crypto/twofish_generic.c`
- Purpose: generic software ECB-style single-block encrypt/decrypt implementation for the Linux CryptoAPI `twofish` cipher.
- Important symbols: round macros `G1`, `G2`, `ENCROUND`, `DECROUND`, cycle macros `ENCCYCLE`/`DECCYCLE`, packing helpers `INPACK`/`OUTUNPACK`, block functions `twofish_encrypt()` and `twofish_decrypt()`, and registered `crypto_alg alg`.
- Dependencies/integration: consumes the S-boxes/whitening/round keys initialized by `twofish_setkey()` from `twofish_common.c`; uses `get_unaligned_le32()`/`put_unaligned_le32()` and CryptoAPI registration in `module_init`.
- Risks: macro-heavy round logic is easy to misread; algorithm registration is for `CRYPTO_ALG_TYPE_CIPHER`, so callers need a mode wrapper for IV/chaining; comments say “Encryption Feistel cycles” in decrypt path too, which is harmless but slightly misleading.
- Study notes: whitening uses `ctx->w[0..7]`, round subkeys use `ctx->k[]`, and the output word order is swapped (`c,d,a,b`) per Twofish structure.
