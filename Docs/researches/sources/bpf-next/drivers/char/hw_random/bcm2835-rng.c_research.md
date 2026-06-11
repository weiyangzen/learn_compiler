# Research: sources/bpf-next/drivers/char/hw_random/bcm2835-rng.c

Source group: `group-001083-cffe1378da0e`
Grouped report: `Docs/researches/groups/group-001083-cffe1378da0e_research.md`

## `sources/bpf-next/drivers/char/hw_random/bcm2835-rng.c`
- Purpose: Broadcom BCM2835/BCM63xx-style RNG driver with optional interrupt masking and clock/reset control.
- Important symbols: `rng_readl`/`rng_writel` endian-aware accessors, `RNG_WARMUP_COUNT`, `bcm2835_rng_init()` enabling clock, optional reset, interrupt mask, then warmup+enable.
- Dependencies: platform MMIO, optional clock/reset controllers, DT match data for NSP/BCM5301x interrupt masking.
- Integration role: Straightforward platform hwrng provider returning available FIFO words.
- Risks: Read path returns immediately with 0 if no words and `wait==false`; assumes data register can be drained word-by-word after single status sample; no explicit PM.
- Study notes: Big-endian MIPS gets raw accessors because those platforms flip peripheral byte order to CPU-native.
