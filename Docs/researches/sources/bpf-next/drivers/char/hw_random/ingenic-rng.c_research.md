# Research: sources/bpf-next/drivers/char/hw_random/ingenic-rng.c

Source group: `group-001083-cffe1378da0e`
Grouped report: `Docs/researches/groups/group-001083-cffe1378da0e_research.md`

## `sources/bpf-next/drivers/char/hw_random/ingenic-rng.c`
- Purpose: Ingenic pseudo-random/RNG driver covering JZ4780 and X1000 variants.
- Important symbols: version enum, `ingenic_rng_read()` with either `ERNG_READY` polling or fixed `udelay(20)` to avoid bit-shifted repeats, `ingenic_rng_init()` sets `ERNG_ENABLE`.
- Dependencies: platform MMIO, DT match data for SoC version, hwrng core.
- Integration role: Registers a platform RNG source; uses non-devm `hwrng_register`.
- Risks: No devm-managed hwrng registration; read path always returns one word; JZ4780 workaround is timing-based rather than status-based.
- Study notes: Comments explicitly warn continuous reads on older hardware can return shifted previous data.
