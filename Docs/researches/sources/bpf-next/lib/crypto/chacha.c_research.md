# Research: sources/bpf-next/lib/crypto/chacha.c

Source group: `group-003961-bc2fe1ffc320`
Grouped report: `Docs/researches/groups/group-003961-bc2fe1ffc320_research.md`

## `sources/bpf-next/lib/crypto/chacha.c`
- Purpose: thin dispatch layer for ChaCha stream encryption and HChaCha block derivation, selecting generic or arch-specialized code.
- Important symbols/config: `chacha_crypt_generic()` loops blockwise with a stack `stream` buffer; `CONFIG_CRYPTO_LIB_CHACHA_ARCH` can override via included `chacha.h`; exported entry points are `chacha_crypt()` and `hchacha_block()`.
- Dependencies/integration: depends on `chacha_block_generic()`, `hchacha_block_generic()`, and `crypto_xor_cpy()`. Module init hooks are optional via `chacha_mod_init_arch`.
- Risks/study notes: this file owns almost no algorithmic policy; correctness depends on state initialization elsewhere and on arch overrides matching generic semantics.
