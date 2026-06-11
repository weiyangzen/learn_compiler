# Research: sources/bpf-next/arch/x86/crypto/twofish_glue.c

Source group: `group-000905-4530d34072be`
Grouped report: `Docs/researches/groups/group-000905-4530d34072be_research.md`

## `sources/bpf-next/arch/x86/crypto/twofish_glue.c`
Purpose: registers the base scalar `twofish-asm` block cipher as a legacy `crypto_alg` cipher, not a skcipher mode wrapper.

Important symbols/configuration: exports `twofish_enc_blk` and `twofish_dec_blk`; wraps them in `twofish_encrypt/decrypt`; registers a single `crypto_alg` named `"twofish"`/driver `"twofish-asm"` at priority 200 with `CRYPTO_ALG_TYPE_CIPHER`.

Dependencies/integration: depends on scalar assembly and `twofish_setkey`. This is the base algorithm provider that higher-level mode wrappers can build on elsewhere.

Risks/study notes: unlike the other glue files in this subset, this uses the older cipher API (`crypto_tfm`) instead of `crypto_skcipher`. That makes it useful as an API-era contrast point.
