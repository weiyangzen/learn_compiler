# Research: sources/bpf-next/drivers/mmc/host/mxs-mmc.c

Source group: `group-002320-9f774bd5f803`
Grouped report: `Docs/researches/groups/group-002320-9f774bd5f803_research.md`

## `sources/bpf-next/drivers/mmc/host/mxs-mmc.c`
- Purpose: Freescale MXS SSP-based MMC/SD/SDIO host driver built around DMA-driven command/data transactions.
- Important symbols/configuration: `struct mxs_mmc_host` wraps `struct mxs_ssp` plus current request state, bus width, SDIO IRQ enable, and a `broken_cd` flag. `mxs_mmc_dt_ids` maps DT compatibles to SSP generations.
- Data/command path: `mxs_mmc_start_cmd()` dispatches by MMC command type to `mxs_mmc_bc()`, `mxs_mmc_ac()`, or `mxs_mmc_adtc()`. All command submission is expressed as SSP PIO words sent through DMA; ADTC first stages command words, then re-prepares DMA for data SGs. Completion is mostly driven by DMA callback `mxs_mmc_dma_irq_callback()` and `mxs_mmc_request_done()`.
- Dependencies/integration: MMC core, GPIO CD/RO helpers, regulator `vmmc`, `stmp_reset_block()`, `mxs_ssp_set_clk_rate()`, DMAEngine, and platform resources/DT.
- Risks: IRQ handler records protocol errors but does not itself finish requests; completion depends on DMA callback ordering. `dma_map_sg()` return value is ignored in `mxs_mmc_prep_dma()`. Read data size may be coerced to one block if SG byte count mismatches `blocks * blksz`, which avoids bad programming but hides malformed requests.
- Study notes: the core design is “DMA for everything”, including command-only traffic; inspect the old/new SSP register layout branches and how timeout programming is derived from `timeout_ns` via `mxs_ns_to_ssp_ticks()`.
