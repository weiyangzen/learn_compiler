# Research: sources/bpf-next/arch/arm64/crypto/aes-neonbs-glue.c

Source group: `group-000726-90fa31c69e2e`
Grouped report: `Docs/researches/groups/group-000726-90fa31c69e2e_research.md`

## `sources/bpf-next/arch/arm64/crypto/aes-neonbs-glue.c`
- Purpose: Linux crypto API registration and request-walk glue for the bit-sliced AES backend. It wires assembly routines into `skcipher` algorithms for `ecb(aes)`, `cbc(aes)`, `ctr(aes)`, and `xts(aes)`, with `scoped_ksimd()` guarding SIMD use.
- Important symbols/config: `aesbs_ctx`, `aesbs_cbc_ctr_ctx`, `aesbs_xts_ctx`; `aesbs_setkey`, `aesbs_cbc_ctr_setkey`, `aesbs_xts_setkey`; algorithm table `aes_algs[]`; init gate `cpu_have_named_feature(ASIMD)`. Risks/study notes: CBC encrypt and CTR/XTS tails deliberately fall back to non-bitsliced NEON helpers (`neon_aes_*`), so behavior is split across implementations; block rounding to 8-way chunks and XTS ciphertext-stealing subrequests are the main integration subtleties.
