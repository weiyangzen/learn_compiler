# Research: sources/bpf-next/lib/crypto/chacha-block-generic.c

Source group: `group-003961-bc2fe1ffc320`
Grouped report: `Docs/researches/groups/group-003961-bc2fe1ffc320_research.md`

## `sources/bpf-next/lib/crypto/chacha-block-generic.c`
- Purpose: generic ChaCha core block functions, producing either a normal ChaCha keystream block or the HChaCha subkey block.
- Important symbols/config: `chacha_permute()` performs 20- or 12-round quarter-round schedule; `chacha_block_generic()` adds original state and increments `state->x[12]`; `hchacha_block_generic()` omits feed-forward and extracts words for XChaCha.
- Dependencies/integration: relies on `struct chacha_state`, `CHACHA_BLOCK_SIZE`, `HCHACHA_OUT_WORDS`, `rol32()`, `put_unaligned_le32()`, and `chacha_zeroize_state()` from `<crypto/chacha.h>`.
- Risks/study notes: only round counts 20 and 12 are accepted via `WARN_ON_ONCE`; counter increment is 32-bit at `x[12]` only, so callers must own nonce/counter layout and overflow policy.
