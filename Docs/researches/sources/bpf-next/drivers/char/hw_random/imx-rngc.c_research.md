# Research: sources/bpf-next/drivers/char/hw_random/imx-rngc.c

Source group: `group-001083-cffe1378da0e`
Grouped report: `Docs/researches/groups/group-001083-cffe1378da0e_research.md`

## `sources/bpf-next/drivers/char/hw_random/imx-rngc.c`
- Purpose: Freescale i.MX RNGB/RNGC driver with interrupt-driven self-test/seed generation and runtime PM.
- Important symbols: `imx_rngc_self_test()`, `imx_rngc_init()` seeding loop with retry on statistical error, IRQ helpers `imx_rngc_irq_mask_clear()`/`imx_rngc_irq_unmask()`, `rng.quality = 19`.
- Dependencies: platform MMIO, clock, IRQ, runtime PM, DT compatible `fsl,imx25-rngb`.
- Integration role: Higher-assurance RNG provider that performs startup self-test and auto-seeding before serving FIFO output.
- Risks: Read path treats any empty FIFO/error as end-of-read and returns `-EIO` if nothing copied; init depends on interrupt/completion timing; self-test is module-param controlled and defaults on.
- Study notes: Automatic reseeding is enabled after successful init via `RNGC_CTRL_AUTO_SEED`.
