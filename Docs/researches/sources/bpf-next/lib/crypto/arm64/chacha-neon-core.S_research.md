# Research: sources/bpf-next/lib/crypto/arm64/chacha-neon-core.S

Source group: `group-003960-0321e2f1785a`
Grouped report: `Docs/researches/groups/group-003960-0321e2f1785a_research.md`

## `sources/bpf-next/lib/crypto/arm64/chacha-neon-core.S`
- Purpose: NEON helpers for ChaCha and HChaCha on arm64, including 1-block and 4-block XOR paths.
- Important symbols: local `chacha_permute`, exported `chacha_block_xor_neon`, `hchacha_block_neon`, and `chacha_4block_xor_neon`; `.Lpermute`, `CTRINC`, and `ROT8` support rotations and masked tail stores.
- Dependencies/config: uses NEON/AArch64 integer instructions only; no feature probing here.
- Integration role: acceleration backend used by `chacha.h` when ASIMD is available.
- Risks: `chacha_4block_xor_neon` has complex mixed scalar/vector processing and overlapping tail stores for partial output. Correctness depends on the byte-count and counter update contract from the wrapper.
- Study notes: the 4-block function also computes a fifth block scalarly so that tails up to 5 blocks can be handled efficiently.
