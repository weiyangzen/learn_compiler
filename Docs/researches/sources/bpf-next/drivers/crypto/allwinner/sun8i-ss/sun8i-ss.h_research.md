# Research: sources/bpf-next/drivers/crypto/allwinner/sun8i-ss/sun8i-ss.h

Source group: `group-001221-eb236b6163f5`
Grouped report: `Docs/researches/groups/group-001221-eb236b6163f5_research.md`

## `sources/bpf-next/drivers/crypto/allwinner/sun8i-ss/sun8i-ss.h`
Purpose: shared hardware/API header for the SS driver, defining register bits, SoC capability tables, flow/device/request/TFM contexts, and algorithm template layout. Important symbols: `struct sun8i_ss_flow` carries per-flow engine, IV scratch, hash padding/result buffers; `struct sun8i_cipher_req_ctx` and `struct sun8i_ss_hash_reqctx` are the software-side hardware work descriptors; `struct sun8i_ss_alg_template` stores mutable registration/stats data for skcipher/rng/ahash templates. Dependencies/integration: consumed by every SS source file; its macros encode register fields such as `SS_FLOW0/1`, `SS_OP_CBC`, `SS_PRNG_CONTINUE`, and SG limits that drive fallback logic. Risks/study notes: sentinel capability arrays again use plain `char` with `0xFF` not-supported markers; several request structs end with embedded CryptoAPI requests and depend on stable trailing layout.
