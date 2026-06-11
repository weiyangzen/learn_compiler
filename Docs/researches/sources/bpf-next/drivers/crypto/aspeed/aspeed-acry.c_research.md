# Research: sources/bpf-next/drivers/crypto/aspeed/aspeed-acry.c

Source group: `group-001222-01f4ea1a0edb`
Grouped report: `Docs/researches/groups/group-001222-01f4ea1a0edb_research.md`

## `sources/bpf-next/drivers/crypto/aspeed/aspeed-acry.c`
- Purpose: AST2600 ACRY RSA accelerator driver implementing Linux `akcipher` `"rsa"` with `crypto_engine` queuing, DMA-fed operand staging, interrupt completion, and software fallback for oversized keys.
- Important symbols/configuration: register block macros for trigger/DMA/key length/status; `ASPEED_ACRY_RSA_MAX_KEY_LEN` = 512 bytes (4096-bit max); `aspeed_acry_dev` owns MMIO, AHBC regmap, DMA buffer, SRAM mapping tables, engine, and tasklet; `aspeed_acry_ctx` stores parsed RSA key parts plus fallback tfm.
- Dependencies: Linux crypto RSA parsing (`rsa_parse_{pub,priv}_key`), `crypto_engine`, scatterwalk, DMA API, `syscon`/`regmap` to toggle AHBC SRAM protection, platform IRQ/clock/of glue.
- Integration role: binds to `"aspeed,ast2600-acry"`, registers one async `"aspeed-rsa"` algorithm, maps host-order modulus/exponent/data into the hardware SRAM layout, then copies result back from mapped SRAM on IRQ/tasklet completion.
- Risks: `aspeed_acry_rsa_exit_tfm()` frees only the fallback tfm and never calls `aspeed_rsa_key_free()`, so copied key material appears leaked and not wiped on tfm teardown; repeated `setkey` also does not free prior `n/e/d` first; decrypt path validates `ctx->d` but copies from `ctx->key.d`, which is inconsistent with the duplicated sensitive buffers; helper functions use `static` scratch buffers, which are shared across all devices/requests and are risky under cross-device concurrency.
- Study notes: the core hardware quirk is the custom SRAM index mapping built by `aspeed_acry_sram_mapping()` and then consumed by `aspeed_acry_rsa_ctx_copy()`, `aspeed_acry_rsa_sg_copy_to_buffer()`, and `aspeed_acry_rsa_transfer()`; request flow is `encrypt/decrypt -> handle_queue -> do_request -> rsa_trigger -> IRQ -> tasklet -> rsa_transfer -> finalize`.
