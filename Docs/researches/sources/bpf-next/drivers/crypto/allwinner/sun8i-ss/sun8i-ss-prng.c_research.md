# Research: sources/bpf-next/drivers/crypto/allwinner/sun8i-ss/sun8i-ss-prng.c

Source group: `group-001221-eb236b6163f5`
Grouped report: `Docs/researches/groups/group-001221-eb236b6163f5_research.md`

## `sources/bpf-next/drivers/crypto/allwinner/sun8i-ss/sun8i-ss-prng.c`
Purpose: Security System PRNG implementation as a CryptoAPI RNG. Important symbols: `sun8i_ss_prng_generate()` asks hardware for extra bytes so it can refresh the software-held seed, aligns the allocation to cacheline size, programs IV/key/destination registers directly under `ss->mlock`, waits for completion on a chosen flow, then copies output and updates `ctx->seed`; `sun8i_ss_prng_seed()`/`_init()`/`_exit()` manage seed lifetime. Dependencies/integration: depends on `sun8i_ss_get_engine_number()` but bypasses `crypto_engine` because RNG requests are synchronous; uses runtime PM per request and `PRNG_DATA_SIZE`/`PRNG_SEED_SIZE` from the header. Risks/study notes: the code intentionally holds the global mutex across the hardware run because RNG lacks per-flow engine serialization, so one PRNG request blocks all other flows; `src`/`slen` RNG call parameters are ignored in favor of TFM seed state.
