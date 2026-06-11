# Research: sources/bpf-next/drivers/char/hw_random/mxc-rnga.c

Source group: `group-001083-cffe1378da0e`
Grouped report: `Docs/researches/groups/group-001083-cffe1378da0e_research.md`

## `sources/bpf-next/drivers/char/hw_random/mxc-rnga.c`
- Purpose: Freescale i.MX RNGA driver using FIFO level polling and explicit GO/SLEEP control.
- Important symbols: `mxc_rnga_data_present()`, `mxc_rnga_data_read()` clearing error interrupts after reads, `mxc_rnga_init()` waking block and checking oscillator health, `mxc_rnga_cleanup()` stopping generation.
- Dependencies: platform MMIO, enabled clock, DT compatibles for i.MX21/i.MX31, hwrng core.
- Integration role: Older-style RNG provider using the split data-present/data-read core API.
- Risks: Probe forgets to call `platform_set_drvdata()`, so `mxc_rnga_remove()` will not recover the state it expects; read path returns 0 on post-read error and drops the sampled word.
- Study notes: This is a clear legacy counterpart to the newer interrupt-driven `imx-rngc.c`.
