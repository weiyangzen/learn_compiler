# Research: sources/bpf-next/drivers/char/hw_random/ingenic-trng.c

Source group: `group-001083-cffe1378da0e`
Grouped report: `Docs/researches/groups/group-001083-cffe1378da0e_research.md`

## `sources/bpf-next/drivers/char/hw_random/ingenic-trng.c`
- Purpose: Ingenic X1830 true RNG driver.
- Important symbols: `CFG_GEN_EN`, `STATUS_RANDOM_RDY`, `ingenic_trng_read()` polling readiness, `ingenic_trng_init()`/`cleanup()` toggling generator enable.
- Dependencies: platform MMIO, enabled clock, DT compatible `"ingenic,x1830-dtrng"`, hwrng core.
- Integration role: Cleaner true-RNG counterpart to `ingenic-rng.c`, using devm registration and explicit ready status.
- Risks: Read path ignores `max` beyond one word and logs timeout through `pr_err`; no PM or batching.
- Study notes: This file is a minimal platform wrapper: enable, poll, read 32 bits.
