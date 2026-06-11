# Research: sources/bpf-next/crypto/cmac.c

Source group: `group-000970-ab7d76703d5e`
Grouped report: `Docs/researches/groups/group-000970-ab7d76703d5e_research.md`

## `sources/bpf-next/crypto/cmac.c`
- Implements the `cmac` shash template on top of a block cipher. `crypto_cmac_digest_setkey()` encrypts the zero block and derives CMAC subkeys (`K1`, `K2`) in GF(2^64) or GF(2^128), while update/final logic maintains the previous block state and applies padding plus the appropriate subkey in `crypto_cmac_digest_finup()`.
- Integration is template-based (`cmac(<cipher>)`) and supports only 8- or 16-byte block ciphers. Risks/study notes: subkeys are stored inline after `cmac_tfm_ctx`, finalization depends on whether the last block is complete, and clone support uses `crypto_clone_cipher()` so it inherits that helper’s restrictions.
