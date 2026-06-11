# Research: sources/bpf-next/drivers/crypto/rockchip/rk3288_crypto_skcipher.c

Source group: `group-001249-bb7d97f4aecf`
Grouped report: `Docs/researches/groups/group-001249-bb7d97f4aecf_research.md`

## `sources/bpf-next/drivers/crypto/rockchip/rk3288_crypto_skcipher.c`
- Purpose: RK3288 symmetric cipher frontend for Linux crypto `skcipher`, exposing AES/DES/3DES ECB/CBC variants and routing eligible requests to the Rockchip engine.
- Important symbols: `rk_cipher_need_fallback()` enforces HW constraints on `cryptlen`, SG alignment, and equal src/dst chunking; `rk_cipher_run()` is the engine worker that does PM resume, DMA mapping, per-SG IV chaining, timeout handling, and request finalization; `rk_cipher_tfm_init()/exit()` allocate and free the software fallback tfm.
- Configuration/registration: six `struct rk_crypto_tmp` instances register `ecb/cbc(aes|des|des3_ede)` with `CRYPTO_ALG_ASYNC | CRYPTO_ALG_NEED_FALLBACK`, driver priorities 300, and per-algorithm align masks (`0x0f` for AES, `0x07` for DES).
- Dependencies: Linux crypto engine, scatterwalk helpers, DMA mapping, runtime PM, and Rockchip register/mode definitions from `rk3288_crypto.h` plus `get_rk_crypto()`.
- Integration role: request wrappers only set `rctx->mode`; all heavy lifting is centralized in `rk_cipher_run()` and `rk_cipher_hw_init()`, so this file is the skcipher-facing half of a larger RK3288 crypto driver.
- Risks: `rk_cipher_need_fallback()` only checks SG offsets/segment lengths, so behavior depends on external guarantees for DMA-safe buffers; timeout path returns `-EFAULT` after waiting but does not show explicit HW reset here; IV handling is subtle and split across encrypt/decrypt paths and per-segment backup buffers.
- Study notes: the main design pattern is “strict admission to HW, otherwise synchronous software fallback”; counters in `rk_crypto_tmp` (`stat_fb_*`, `stat_req`) are the main observability points visible here.
