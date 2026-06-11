# Research: sources/bpf-next/crypto/sm4_generic.c

Source group: `group-000974-2dea4a2b47c4`
Grouped report: `Docs/researches/groups/group-000974-2dea4a2b47c4_research.md`

## `sources/bpf-next/crypto/sm4_generic.c`
- Purpose: registers the generic block-cipher API implementation for SM4 using the primitives from `sm4.c`.
- Important symbols/config: `sm4_setkey()`, `sm4_encrypt()`, `sm4_decrypt()`, and `sm4_alg`; the algorithm is registered as `CRYPTO_ALG_TYPE_CIPHER` with names `"sm4"` / `"sm4-generic"`, priority `100`, block size `SM4_BLOCK_SIZE`, and `cra_ctxsize = sizeof(struct sm4_ctx)`.
- Dependencies/integration: consumes `sm4_expandkey()` and `sm4_crypt_block()` from the SM4 library; registration is via the older cipher API (`crypto_alg.cra_u.cipher`), not the skcipher frontend.
- Risks/study notes: because this is a bare block cipher, mode composition happens elsewhere (`ecb(sm4)`, `cbc(sm4)`, etc.); key validation is delegated entirely to `sm4_expandkey()`, so behavior is straightforward but intentionally minimal.
