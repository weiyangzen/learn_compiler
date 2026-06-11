# Research: sources/bpf-next/drivers/crypto/rockchip/rk3288_crypto.h

Source group: `group-001248-43cfdefd9ef5`
Grouped report: `Docs/researches/groups/group-001248-43cfdefd9ef5_research.md`

## `sources/bpf-next/drivers/crypto/rockchip/rk3288_crypto.h`
- Purpose: Rockchip crypto register definitions, core structs, statistics container, and cross-file externs.
- Important symbols: register maps for interrupt/control/config, AES/TDES/HASH blocks; helper macros `CRYPTO_READ/WRITE`; runtime structs `rk_crypto_info`, `rk_cipher_ctx/rctx`, `rk_ahash_ctx/rctx`, and `rk_crypto_tmp`.
- Dependencies/integration: shared by Rockchip core, skcipher, and ahash files; `rk_crypto_tmp` wraps either skcipher or ahash engine algorithms plus per-algorithm statistics.
- Risks/study notes: comments note `fallback_req` must remain at the end of `rk_cipher_rctx`; stats fields distinguish several fallback reasons, which helps interpret driver behavior during study.
