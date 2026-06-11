# Research: sources/bpf-next/lib/crypto/arm64/ghash-neon-core.S

Source group: `group-003960-0321e2f1785a`
Grouped report: `Docs/researches/groups/group-003960-0321e2f1785a_research.md`

## `sources/bpf-next/lib/crypto/arm64/ghash-neon-core.S`
- Purpose: accelerated GHASH update using ASIMD polynomial-multiply-over-bytes strategy.
- Important symbols: `pmull_ghash_update_p8`; helper macros `__pmull_p8*`, `__pmull_pre_p8`, and `__pmull_reduce_p8`.
- Dependencies/config: requires NEON/PMULL-style instructions available on arm64; takes `blocks`, digest accumulator, source, and hash subkey.
- Integration role: block-update backend used by `gf128hash.h` for GHASH and as a fallback building block for POLYVAL multiplication.
- Risks: this is a nontrivial bit-sliced multiply/reduction sequence with several precomputed permutation vectors and folded reductions; difficult to modify safely.
- Study notes: the “p8” naming reflects multiplication over byte-polynomial pieces rather than direct 64x64 PMULL decomposition.
