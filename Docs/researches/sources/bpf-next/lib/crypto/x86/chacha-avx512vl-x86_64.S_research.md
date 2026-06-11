# Research: sources/bpf-next/lib/crypto/x86/chacha-avx512vl-x86_64.S

Source group: `group-003966-7dfcc1f38a3b`
Grouped report: `Docs/researches/groups/group-003966-7dfcc1f38a3b_research.md`

## `sources/bpf-next/lib/crypto/x86/chacha-avx512vl-x86_64.S`
- Purpose: AVX-512VL/BW ChaCha XOR backends for 2, 4, and 8 blocks, largely mirroring the AVX2 structure but using newer rotate and masked-load/store instructions.
- Important symbols: `chacha_2block_xor_avx512vl`, `chacha_4block_xor_avx512vl`, `chacha_8block_xor_avx512vl`; constants `CTR2BL`, `CTR4BL`, `CTR8BL`.
- Dependencies/configuration: requires AVX-512VL and AVX-512BW in practice; uses `vprold`, `vpxord`, mask register `k1`, and masked byte moves for tails.
- Integration role: preferred SIMD backend in `x86/chacha.h` when feature checks pass, especially improving tail handling without stack bounce buffers in the 2/4-block paths.
- Risks/study notes: masked tail logic builds a mask with `shld`; this is compact but non-obvious. The 8-block path leverages extra registers (`ymm16`-`ymm31`), so it is tightly coupled to AVX-512 register availability.
