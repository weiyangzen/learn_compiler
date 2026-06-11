# Research: sources/bpf-next/lib/crypto/blake2s.c

Source group: `group-003961-bc2fe1ffc320`
Grouped report: `Docs/researches/groups/group-003961-bc2fe1ffc320_research.md`

## `sources/bpf-next/lib/crypto/blake2s.c`
- Purpose: generic library implementation of BLAKE2s hashing/PRF compression, update, and finalization for kernel crypto users.
- Important symbols/config: `blake2s_sigma` permutation table, `blake2s_increment_counter()`, `blake2s_compress_generic()`, `blake2s_update()`, `blake2s_final()`, `blake2s_set_lastblock()`. `CONFIG_CRYPTO_LIB_BLAKE2S_ARCH` switches `blake2s_compress` to an arch header implementation.
- Dependencies/integration: uses `struct blake2s_ctx` and constants from `<crypto/blake2s.h>`, endian helpers, `unrolled_full`, and exports `blake2s_update`/`blake2s_final` for other kernel code.
- Risks/study notes: `blake2s_update()` intentionally leaves the last block buffered, so block counting/final `inc` behavior matters; finalization zero-pads and passes `ctx->buflen` as the increment for the last block. Debug assertions catch misuse, and `memzero_explicit()` clears sensitive state.
