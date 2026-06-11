# Research: sources/bpf-next/crypto/tea.c

Source group: `group-000974-2dea4a2b47c4`
Grouped report: `Docs/researches/groups/group-000974-2dea4a2b47c4_research.md`

## `sources/bpf-next/crypto/tea.c`
- Purpose: registers three legacy block ciphers: TEA, XTEA, and XETA (the compatibility variant for historically misordered XTEA implementations).
- Important symbols/config: constants for key/block sizes, rounds, and delta; context structs `tea_ctx` / `xtea_ctx`; per-variant `{setkey,encrypt,decrypt}` routines; `tea_algs[3]` registers `"tea"`, `"xtea"`, and `"xeta"` as `CRYPTO_ALG_TYPE_CIPHER`.
- Dependencies/integration: uses the older cipher API with direct block callbacks and unaligned little-endian loads/stores; registration/unregistration is batched with `crypto_register_algs()` / `crypto_unregister_algs()`.
- Risks/study notes: `tea_setkey()` and `xtea_setkey()` ignore `key_len` and always read 16 bytes, relying on crypto-core keysize enforcement rather than local validation; `xtea_decrypt()`/`xeta_decrypt()` cast the context as `struct tea_ctx *`, which works only because the layouts match exactly; XETA exists solely for compatibility with incorrect XTEA implementations, so do not treat it as a standards-correct cipher.
