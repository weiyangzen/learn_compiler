# Research: sources/bpf-next/drivers/crypto/rockchip/rk3288_crypto_ahash.c

Source group: `group-001248-43cfdefd9ef5`
Grouped report: `Docs/researches/groups/group-001248-43cfdefd9ef5_research.md`

## `sources/bpf-next/drivers/crypto/rockchip/rk3288_crypto_ahash.c`
- Purpose: Rockchip ahash implementation for SHA1/SHA256/MD5, using hardware only for digest-style requests and software fallback for incremental or misaligned cases.
- Important symbols/configuration: fallback decision `rk_ahash_need_fallback()`, zero-message special-case handling, register initialization `rk_ahash_reg_init()`, engine run function `rk_hash_run()`, and algorithm descriptors `rk_ahash_sha1/sha256/md5`.
- Main flow: direct `digest()` requests either fallback immediately, return known zero-message digests, or enqueue to the engine; update/final/finup/import/export all delegate to fallback ahash transforms.
- Dependencies: Rockchip core header, crypto engine ahash API, runtime PM, DMA mapping, zero-message digest constants.
- Integration role: exposes hardware digest acceleration while leaving streaming hash semantics entirely to fallback software.
- Risks/study notes: hardware path appears digest-only despite registering full ahash methods; `rk_hash_run()` waits on DMA completion with a fixed 2s timeout and then polls hash status, so long or wedged transfers can stall the engine path.
