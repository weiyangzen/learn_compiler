# Research: sources/bpf-next/lib/crypto/arm/chacha-neon-core.S

Source group: `group-003959-4bf73b08888a`
Grouped report: `Docs/researches/groups/group-003959-4bf73b08888a_research.md`

## `sources/bpf-next/lib/crypto/arm/chacha-neon-core.S`
Contains NEON helper implementations for ChaCha/HChaCha: single-block, four-block, and HChaCha output functions, all sharing the `chacha_permute` core. Important routines are `chacha_block_xor_neon`, `hchacha_block_neon`, and `chacha_4block_xor_neon`; the latter vectorizes four counters in parallel, re-interleaves rows after permutation, and contains careful handling for partial final blocks. Dependencies are NEON, the state matrix layout, and consumers in `arm/chacha.h`. Risks are around the large partial-tail path, counter lane setup, and the assumption that the higher-level wrapper advances `state->x[12]` consistently.
