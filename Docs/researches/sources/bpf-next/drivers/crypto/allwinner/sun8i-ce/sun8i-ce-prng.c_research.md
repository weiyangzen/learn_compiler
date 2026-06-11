# Research: sources/bpf-next/drivers/crypto/allwinner/sun8i-ce/sun8i-ce-prng.c

Source group: `group-001221-eb236b6163f5`
Grouped report: `Docs/researches/groups/group-001221-eb236b6163f5_research.md`

## `sources/bpf-next/drivers/crypto/allwinner/sun8i-ce/sun8i-ce-prng.c`
Purpose: implements CE pseudo-RNG as a CryptoAPI `stdrng`, holding seed material in the TFM context and using flow 3 for generation. Important symbols: `sun8i_ce_prng_seed()` reallocates/stores `ctx->seed`; `sun8i_ce_prng_generate()` rounds output up to `PRNG_DATA_SIZE`, DMA-maps seed and destination, sets `t_key` and `t_iv` to the seed buffer, sets `PRNG_LD`, runs `sun8i_ce_run_task()`, copies bytes out, and rolls the seed forward from generated output. Dependencies/integration: depends on core channel allocation, runtime PM around each request, `variant->prng` and `variant->prng_t_dlen_in_bytes`, and the dedicated `rnglock` serializing flow-3 access. Risks/study notes: `src`/`slen` request parameters are unused because seeding is TFM-stateful; output length bookkeeping includes extra seed-refresh bytes, so debug stats count hardware bytes, not caller-visible bytes; only seeded operation is allowed.
