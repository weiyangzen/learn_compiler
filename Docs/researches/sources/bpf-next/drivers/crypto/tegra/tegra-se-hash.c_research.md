# Research: sources/bpf-next/drivers/crypto/tegra/tegra-se-hash.c

Source group: `group-001251-197cd6edef8b`
Grouped report: `Docs/researches/groups/group-001251-197cd6edef8b_research.md`

## `sources/bpf-next/drivers/crypto/tegra/tegra-se-hash.c`
- Purpose: Tegra SE hash/HMAC driver for SHA1/SHA2/SHA3 and selected HMAC variants, built on the same `crypto_engine`/host1x backend.
- Important symbols:
  - Contexts: `tegra_sha_ctx`, `tegra_sha_reqctx`.
  - Config/command logic: `tegra_sha_get_config()`, `tegra_se_insert_hash_result()`, `tegra_sha_prep_cmd()`.
  - Execution stages: `tegra_sha_do_init()`, `tegra_sha_do_update()`, `tegra_sha_do_final()`, `tegra_sha_do_one_req()`.
  - Fallback layer: `tegra_sha_fallback_*()` and `tegra_sha_init_fallback()`.
  - Registration table: `tegra_hash_algs[]`.
- Dependencies: scatterwalk, DMA coherent buffers, `crypto_engine`, `crypto_ahash` fallback objects, and keyslot management for HMAC.
- Integration role: provides async hash algorithms while preserving incremental state across update/final by storing intermediate results in `intr_res` and replaying them into HW registers.
- Risks visible here:
  - HMAC hardware enablement is effectively restricted by `aes_check_keylen()` in `tegra_hmac_setkey()`: non-128/192/256-bit HMAC keys always fall back, regardless of algorithm block size.
  - `tegra_sha_export()` / `tegra_sha_import()` memcpy raw request context, including DMA buffer pointers/addresses; that is much less robust than talitos’ explicit logical export state.
  - The fallback/non-fallback split is mixed across engine and direct crypto calls; tracing which path uses engine scheduling versus immediate fallback calls is important during debugging.
- Study notes:
  - `tegra_se_insert_hash_result()` is the key hardware-specific quirk handler, especially for SHA-384/512 register word ordering.
  - The driver keeps one residue block and processes only complete blocks during update, then finalizes with the remaining bytes.
