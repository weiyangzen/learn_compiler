# Research: sources/bpf-next/drivers/char/hw_random/airoha-trng.c

Source group: `group-001083-cffe1378da0e`
Grouped report: `Docs/researches/groups/group-001083-cffe1378da0e_research.md`

## `sources/bpf-next/drivers/char/hw_random/airoha-trng.c`
- Purpose: Platform hwrng driver for Airoha EN7581 TRNG with interrupt-driven startup health check and polled data reads.
- Important symbols: register map around `TRNG_IP_RDY`, `TRNG_HEALTH_TEST_STATUS`, `TRNG_RAW_DATA_OUT`; `airoha_trng_init()` enables RNG, exits reset, waits for completion IRQ and readiness bits; `rng.quality = 900`.
- Dependencies: platform IRQ, completion API, `readl_poll_timeout`, DT match `"airoha,en7581-trng"`, hwrng core.
- Integration role: Uses IRQ only for startup health-check completion, then serves 32-bit raw words to the hwrng core.
- Risks: Completion object is only initialized once and not reinitialized in `init()`, so repeated init cycles may observe stale completion state; read path ignores `max` granularity and always returns 4 bytes; health failures only check reset-startup flags.
- Study notes: `RAW_DATA_EN` explicitly selects raw output, not post-processed entropy.
