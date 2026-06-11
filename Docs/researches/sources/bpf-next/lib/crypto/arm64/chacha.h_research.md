# Research: sources/bpf-next/lib/crypto/arm64/chacha.h

Source group: `group-003960-0321e2f1785a`
Grouped report: `Docs/researches/groups/group-003960-0321e2f1785a_research.md`

## `sources/bpf-next/lib/crypto/arm64/chacha.h`
- Purpose: arm64 ChaCha/HChaCha dispatch wrapper.
- Important symbols/config: static key `have_neon`; `chacha_doneon()` batches up to 5 blocks at a time; `hchacha_block_arch()` and `chacha_crypt_arch()` choose generic vs NEON; `chacha_mod_init_arch()` enables ASIMD support.
- Dependencies: generic ChaCha/HChaCha routines, `crypto_simd_usable()`, and SIMD scope helpers.
- Integration role: policy layer that decides when the assembly helpers are safe and worthwhile.
- Risks: the one-block NEON path copies through a stack buffer for partial blocks, while larger paths assume the 4-block helper’s tail semantics. Counter increments rely on `DIV_ROUND_UP(l, CHACHA_BLOCK_SIZE)`.
- Study notes: NEON is only used for payloads larger than one block; short inputs stay generic to avoid setup cost and awkward tail handling.
