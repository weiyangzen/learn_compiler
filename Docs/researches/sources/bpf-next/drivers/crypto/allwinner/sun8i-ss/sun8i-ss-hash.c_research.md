# Research: sources/bpf-next/drivers/crypto/allwinner/sun8i-ss/sun8i-ss-hash.c

Source group: `group-001221-eb236b6163f5`
Grouped report: `Docs/researches/groups/group-001221-eb236b6163f5_research.md`

## `sources/bpf-next/drivers/crypto/allwinner/sun8i-ss/sun8i-ss-hash.c`
Purpose: SS hash and HMAC datapath for MD5/SHA1/SHA224/SHA256, with one-shot digest offload and fallback-backed streaming APIs; also includes hardware-assisted `hmac(sha1)`. Important symbols: `sun8i_ss_hmac_setkey()` prepares `ipad`/`opad` and hashes oversized keys; `sun8i_ss_hash_need_fallback()` enforces zero-length, size, SG-count, alignment, and “only last SG may be partial block” rules; `sun8i_ss_hash_run()` builds SG/pad descriptors, optionally performs a two-pass HMAC sequence (`ipad` then `opad`), and finalizes via `crypto_finalize_hash_request()`. Dependencies/integration: relies on per-flow `pad`/`result` buffers from core, `sun8i_ss_run_hash_task()` for register programming, fallback ahash TFM for streaming operations, and the `sun8i_ss_hash_tfm_ctx` HMAC material. Risks/study notes: only digest is accelerated; HMAC support here is explicitly just SHA1; DMA and retry sequencing are intricate, especially the HMAC state machine and SG shifting, so this is a good file to study alongside `sun8i-ss.h` and `sun8i-ss-core.c`.
