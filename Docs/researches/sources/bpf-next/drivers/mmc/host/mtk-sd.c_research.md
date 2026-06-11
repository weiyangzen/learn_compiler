# Research: sources/bpf-next/drivers/mmc/host/mtk-sd.c

Source group: `group-002319-bcc39caae687`
Grouped report: `Docs/researches/groups/group-002319-bcc39caae687_research.md`

## `sources/bpf-next/drivers/mmc/host/mtk-sd.c`
- Purpose: full-featured MediaTek MSDC host driver supporting MMC/SD/SDIO, DMA descriptor engines, runtime PM, tuning, optional CQHCI command queue, optional HSQ software queue, internal/external card-detect, and SoC-specific register quirks.
- Important symbols/configuration: extensive register map and masks; `struct mtk_mmc_compatible` holds per-SoC behavior toggles (`clk_div_bits`, `async_fifo`, `data_tune`, `busy_check`, `support_64g`, `support_new_tx/rx`, etc.), selected from `msdc_of_ids`. `struct msdc_host` contains DMA descriptors, clocks, tuning state, CQE/HSQ state, and saved registers for PM.
- DMA path: scatterlists are pre-mapped in `msdc_prepare_data()`, then `msdc_dma_setup()` fills one GPD plus many BD descriptors with checksums and optional 36-bit address support. Data transfers always use DMA in the normal request path.
- Request/IRQ flow: `msdc_ops_request()` optionally preps DMA, starts SBC/CMD, then `msdc_irq()` dispatches command completion via `msdc_cmd_done()` and data completion via `msdc_data_xfer_done()`. A delayed work item synthesizes timeout recovery if hardware never interrupts.
- Clock/timing/tuning: `msdc_set_mclk()` handles several divider modes including DDR and HS400 special cases, restores saved/default tuning based on speed, and updates timeout programming. Tuning logic scans delay cells for command/data windows (`msdc_tune_response`, `msdc_tune_data`, `msdc_tune_together`) and stores chosen settings.
- Integration role: one driver covers many SoCs by centralizing quirks in compatibility tables rather than separate source files. It also bridges to `cqhci` and `mmc_hsq` subsystems when supported by DT/caps.
- Dependencies: pinctrl, regulators, reset, runtime PM, dedicated wake IRQ support, MMC core tuning/CQE/HSQ helpers, DMA coherent memory for descriptor rings, and DT properties for timing knobs (`mediatek,latch-ck`, HS400 delays, tuning-step, `supports-cqe`).
- Risks: this is a high-complexity state machine with many feature interactions: runtime PM + SDIO wake IRQ, CQE vs HSQ vs plain requests, saved tuning vs clock changes, and different top-register layouts depending on SoC. Error recovery aggressively resets hardware, which is correct here but important when reasoning about in-flight state.
- Study notes: use the compatibility table as the entry point, then follow `msdc_drv_probe()` -> `msdc_init_hw()` -> `msdc_set_mclk()` -> request/IRQ/tuning paths. Distinguish three layers: generic request engine, SoC quirk application, and optional CQE/HSQ integration.
