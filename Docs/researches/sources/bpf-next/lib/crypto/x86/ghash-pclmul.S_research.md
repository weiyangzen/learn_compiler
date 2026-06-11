# Research: sources/bpf-next/lib/crypto/x86/ghash-pclmul.S

Source group: `group-003966-7dfcc1f38a3b`
Grouped report: `Docs/researches/groups/group-003966-7dfcc1f38a3b_research.md`

## `sources/bpf-next/lib/crypto/x86/ghash-pclmul.S`
- Purpose: PCLMULQDQ implementation of GF(2^128) multiply and GHASH block processing.
- Important symbols: local `__clmul_gf128mul_ble`; exported `polyval_mul_pclmul` and `ghash_blocks_pclmul`; byte-swap mask `.Lbswap_mask`.
- Dependencies/configuration: x86 PCLMULQDQ and SSE registers; Linux frame/linkage macros.
- Integration role: provides the non-AVX multiply primitive used by `gf128hash.h` for POLYVAL multiplication and GHASH streaming. `ghash_blocks_pclmul` byte-swaps each input block before XOR/multiply, matching GHASH bit/byte ordering.
- Risks/study notes: the local multiply helper expects the key already transformed as “hash_key << 1 mod poly” per comment; callers must maintain that contract. The same multiply core is reused for POLYVAL and GHASH, with endian adjustment happening at the block-processing layer.
