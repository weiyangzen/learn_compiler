# Research: sources/bpf-next/drivers/char/hw_random/omap-rng.c

Source group: `group-001084-3024d23d1645`
Grouped report: `Docs/researches/groups/group-001084-3024d23d1645_research.md`

## `sources/bpf-next/drivers/char/hw_random/omap-rng.c`
Shared TI OMAP/Inside Secure RNG driver with per-IP `omap_rng_pdata` describing register maps, output sizes, data-ready logic, and init/cleanup sequences for OMAP2, OMAP4, and EIP76 variants. Integration hinges on DT match data, optional IRQ setup for overflow/shutdown handling, runtime PM, and optional clocks; `omap_rng_do_read()` copies a full hardware output block (`4/8/16` bytes) once `data_present()` reports ready, and `omap4_rng_irq()` re-enables/detunes FROs after shutdown overflow. Risks/study notes: the probe path returns `-EPROBE_DEFER` from later clock lookups after enabling runtime PM without unwinding first, and this file is a good place to study how Linux abstracts multiple register layouts behind one hwrng implementation.
