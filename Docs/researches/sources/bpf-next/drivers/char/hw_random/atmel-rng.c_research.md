# Research: sources/bpf-next/drivers/char/hw_random/atmel-rng.c

Source group: `group-001083-cffe1378da0e`
Grouped report: `Docs/researches/groups/group-001083-cffe1378da0e_research.md`

## `sources/bpf-next/drivers/char/hw_random/atmel-rng.c`
- Purpose: Atmel/Microchip TRNG driver with optional half-rate mode and runtime PM.
- Important symbols: `atmel_trng_wait_ready()`, `atmel_trng_init()` enabling clock and writing `TRNG_KEY | 1` to `TRNG_CR`, DT match data controlling `has_half_rate`, runtime PM autosuspend.
- Dependencies: platform MMIO, clock framework, runtime PM, DT compatibles for `at91sam9g45` and `sam9x60`.
- Integration role: Simple 32-bit word source registered via `devm_hwrng_register`, with power-saving around reads.
- Risks: Read path assumes caller requests at least 4 bytes; non-PM build uses manual init/cleanup in probe/remove while PM build shifts that into runtime callbacks; half-rate selection depends on input clock >100 MHz.
- Study notes: Reading `TRNG_ISR` after `TRNG_ODATA` is intentional to avoid re-reading the same word if ready reasserted between status check and data fetch.
