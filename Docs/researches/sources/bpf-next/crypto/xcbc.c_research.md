# Research: sources/bpf-next/crypto/xcbc.c

Source group: `group-000976-3ac0432afebe`
Grouped report: `Docs/researches/groups/group-000976-3ac0432afebe_research.md`

## `sources/bpf-next/crypto/xcbc.c`
- Purpose: CryptoAPI template implementing XCBC-MAC over an arbitrary 16-byte block cipher.
- Important symbols: fixed subkey seed array `ks`, `struct xcbc_tfm_ctx` holding child cipher plus two derived constants, `crypto_xcbc_digest_setkey()`, block-only `update`/`finup`, and template constructor `xcbc_create()`.
- Dependencies/integration: builds a shash instance from a spawned `crypto_cipher`; requires `alg->cra_blocksize == 16`; registered as template `xcbc`, so users instantiate forms like `xcbc(aes)`.
- Risks: global `ks` is mutable `static u_int32_t` instead of `const`; not functionally wrong here but unnecessary. Update/finup assume block-only calling convention and do no internal buffering. Security depends entirely on correct child-cipher key setup and blocksize enforcement.
- Study notes: `setkey()` derives K1/K2/K3 by encrypting three constant blocks under the input key, then rekeys the child cipher with derived `key1`, matching XCBC construction.
