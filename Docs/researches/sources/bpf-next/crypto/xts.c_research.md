# Research: sources/bpf-next/crypto/xts.c

Source group: `group-000976-3ac0432afebe`
Grouped report: `Docs/researches/groups/group-000976-3ac0432afebe_research.md`

## `sources/bpf-next/crypto/xts.c`
- Purpose: XTS mode template for 16-byte block ciphers, including ciphertext stealing for non-block-multiple lengths.
- Important symbols: `xts_tfm_ctx`, `xts_request_ctx`, `xts_setkey()`, tweak walkers `xts_xor_tweak_pre/post()`, CTS helpers `xts_cts_final()`/`xts_cts_done()`, request setup `xts_init_crypt()`, and template constructor `xts_create()`.
- Dependencies/integration: composes a spawned skcipher child plus a separate spawned `crypto_cipher` for tweak generation; uses `gf128mul_x_ble()` and `le128_xor()` from the XTS/GF128 helpers; exported as template `xts`.
- Risks: accepts only ciphers with 16-byte blocks and zero IV size; naming logic is brittle and depends on an `ecb(...)` backend name. CTS path is subtle, especially the different tweak advancement rules for encrypt vs decrypt near the tail block.
- Study notes: data cipher uses key1, tweak cipher uses key2. The implementation avoids temporary full-buffer copies by XORing tweak masks before and after child ECB encryption/decryption.
