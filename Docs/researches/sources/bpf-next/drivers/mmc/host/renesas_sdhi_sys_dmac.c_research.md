# Research: sources/bpf-next/drivers/mmc/host/renesas_sdhi_sys_dmac.c

Source group: `group-002320-9f774bd5f803`
Grouped report: `Docs/researches/groups/group-002320-9f774bd5f803_research.md`

## `sources/bpf-next/drivers/mmc/host/renesas_sdhi_sys_dmac.c`
- Purpose: Renesas SDHI backend using external system DMAEngine channels rather than the controller’s internal DMAC.
- Important symbols/configuration: small set of `of_data` profiles for default/RZ/R-Car Gen1/Gen2 hardware, runtime PM ops, and a `tmio_mmc_dma_ops` implementation built on generic DMAEngine channels.
- Data/DMA path: `renesas_sdhi_sys_dmac_request_dma()` acquires/configures RX/TX channels and a bounce page; `start_dma_rx()`/`start_dma_tx()` validate alignment, optionally substitute the bounce buffer, map SG, and submit a single DMA descriptor. Callback waits for the MMC `DATAEND` completion before calling `tmio_mmc_do_data_irq()`.
- Dependencies/integration: sits on top of `renesas_sdhi_probe()` and `tmio_mmc`; needs compatible DMA channels, SG mapping, and a completion object coordinated with the core’s data-end hook.
- Risks: DMA failure permanently drops back to PIO by releasing both channels. Minimum DMA length is 8 bytes. Alignment rules are strict and can trigger bounce-buffer or PIO fallback. Unlike the internal-DMAC backend, no pre/post request mapping reuse is implemented.
- Study notes: compare with `renesas_sdhi_internal_dmac.c` to see the split between shared SDHI logic and backend-specific DMA mechanics; this backend is simpler, more generic, and more dependent on DMAEngine channel availability.
