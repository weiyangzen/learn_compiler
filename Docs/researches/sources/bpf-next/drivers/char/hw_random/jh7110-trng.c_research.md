# Research: sources/bpf-next/drivers/char/hw_random/jh7110-trng.c

Source group: `group-001083-cffe1378da0e`
Grouped report: `Docs/researches/groups/group-001083-cffe1378da0e_research.md`

## `sources/bpf-next/drivers/char/hw_random/jh7110-trng.c`
- Purpose: StarFive JH7110 TRNG driver using interrupts/completions for random generation and reseed operations, plus runtime PM and clocks/resets.
- Important symbols: control/status/interrupt register set, module params `autoreq` and `autoage`, `starfive_trng_cmd()` serializing writes to `CTRL`, `starfive_trng_irq()` completing random/reseed events and auto-reseeding on lockup.
- Dependencies: platform MMIO, IRQ, clocks, reset controller, runtime PM, DT compatible `"starfive,jh7110-trng"`.
- Integration role: Configures automatic reseed counters, triggers generate/reseed commands, and copies 128- or 256-bit result windows to hwrng callers.
- Risks: `pm_runtime_get_sync()` error handling is absent in read path; completion waits use microsecond-derived jiffies and can time out under scheduling noise; fields `mission`/`reseed` are set but unused in visible code.
- Study notes: The driver currently defaults to `PRNG_256BIT` mode and bounds each read to one hardware result block.
