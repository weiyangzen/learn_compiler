# Research: sources/bpf-next/drivers/char/hw_random/hisi-rng.c

Source group: `group-001083-cffe1378da0e`
Grouped report: `Docs/researches/groups/group-001083-cffe1378da0e_research.md`

## `sources/bpf-next/drivers/char/hw_random/hisi-rng.c`
- Purpose: HiSilicon Hip04/Hip05 RNG driver with configurable seed source.
- Important symbols: module param `seed_sel`, `hisi_rng_init()` seeds hardware using `get_random_bytes()` then enables LFSR or ring-oscillator reseeding, `hisi_rng_read()` returns one 32-bit word.
- Dependencies: platform MMIO, DT compatibles, hwrng core, kernel RNG for initial seed.
- Integration role: Simple platform hwrng provider for SoC RNG block.
- Risks: Read path ignores `max` and `wait`; module param uses old `S_IRUGO`; entropy quality is not declared, so core defaulting applies.
- Study notes: Hardware can auto-reload from either LFSR or ring oscillator depending on `seed_sel`.
