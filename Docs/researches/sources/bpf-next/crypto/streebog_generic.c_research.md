# Research: sources/bpf-next/crypto/streebog_generic.c

Source group: `group-000974-2dea4a2b47c4`
Grouped report: `Docs/researches/groups/group-000974-2dea4a2b47c4_research.md`

## `sources/bpf-next/crypto/streebog_generic.c`
- Purpose: generic implementation of the Streebog hash function, registering both 256-bit and 512-bit shash variants.
- Important symbols/config: large precomputed constants `C` and `Ax`, compression helpers `streebog_{xor,xlps,round,add512,g}`, block/final stages `streebog_stage2()` / `streebog_stage3()`, and shash ops `{streebog_init,update,finup}`; both algorithms set `CRYPTO_AHASH_ALG_BLOCK_ONLY`.
- Dependencies/integration: depends on `crypto/internal/hash.h` and `crypto/streebog.h`; by using `BLOCK_ONLY`, it relies on `shash.c`’s generic partial-block buffering rather than implementing arbitrary-length `update()` internally.
- Risks/study notes: `streebog_update()` returns the leftover byte count instead of finalizing it, which is correct only in conjunction with the block-only shash wrapper; `streebog_stage3()` performs final padding, length accumulation, Sigma accumulation, and the two final `g()` invocations, so it is the main correctness hotspot.
