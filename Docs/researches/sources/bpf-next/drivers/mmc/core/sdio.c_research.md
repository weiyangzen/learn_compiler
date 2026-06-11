# Research: sources/bpf-next/drivers/mmc/core/sdio.c

Source group: `group-002315-4bff6d8f1173`
Grouped report: `Docs/researches/groups/group-002315-4bff6d8f1173_research.md`

## `sources/bpf-next/drivers/mmc/core/sdio.c`
Purpose: SDIO and SDIO-combo card discovery, CCCR/CIS/function initialization, bus-width/high-speed/UHS setup, PM, reset, and attach logic. Important symbols: `sdio_read_cccr()`, `sdio_init_func()`, `sdio_enable_4bit_bus()`, `sdio_enable_hs()`, `mmc_sdio_init_card()`, `mmc_attach_sdio()`, `mmc_sdio_suspend/resume()`, `mmc_sdio_hw_reset()`, and `mmc_sdio_ops`. Dependencies: SDIO command helpers from `sdio_ops.c`, SD helpers from `sd.c`/`sd_ops.c`, CIS parsing from `sdio_cis.c`, function bus registration from `sdio_bus.c`, and runtime PM. Integration role: top-level control plane for I/O-only and combo cards; it later instantiates per-function devices handled by the SDIO bus layer. Risks: retry/voltage-switch flow is subtle and may discard UHS if CCCR read fails; combo-card paths can downgrade to SDIO-only if memory init fails; suspend behavior depends on per-function driver PM support and host keep-power flags. Study notes: follow `mmc_attach_sdio() -> mmc_sdio_init_card() -> sdio_init_func()/sdio_add_func()`; combo cards borrow SD memory setup via `mmc_sd_setup_card()` and can swap device type to `sd_type`.
