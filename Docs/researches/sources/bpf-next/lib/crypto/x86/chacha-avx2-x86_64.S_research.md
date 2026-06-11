# Research: sources/bpf-next/lib/crypto/x86/chacha-avx2-x86_64.S

Source group: `group-003966-7dfcc1f38a3b`
Grouped report: `Docs/researches/groups/group-003966-7dfcc1f38a3b_research.md`

## `sources/bpf-next/lib/crypto/x86/chacha-avx2-x86_64.S`
- Purpose: AVX2 ChaCha stream/block XOR backends processing 2, 4, or 8 blocks in parallel.
- Important symbols: `chacha_2block_xor_avx2`, `chacha_4block_xor_avx2`, `chacha_8block_xor_avx2`; constants `ROT8`, `ROT16`, `CTRINC`, `CTR2BL`, `CTR4BL`.
- Dependencies/configuration: x86-64 AVX2 ISA; uses lane shuffles, vector rotates via shuffle/shift, and partial-tail handling through stack scratch buffers.
- Integration role: high-throughput backend selected by `x86/chacha.h` when AVX2 is available; implements both full-block loops and partial-final-block XOR.
- Risks/study notes: tail handling copies residual bytes to a temporary aligned stack region, XORs there, then copies back; correctness depends on careful stack restoration. Study the 8-block function separately: it uses full-state transposition rather than the 2/4-block “matrix pair” approach.
