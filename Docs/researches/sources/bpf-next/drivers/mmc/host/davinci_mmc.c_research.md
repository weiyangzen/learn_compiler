# Research: sources/bpf-next/drivers/mmc/host/davinci_mmc.c

Source group: `group-002317-c76e4ace749c`
Grouped report: `Docs/researches/groups/group-002317-c76e4ace749c_research.md`

## `sources/bpf-next/drivers/mmc/host/davinci_mmc.c`
- Purpose: TI DaVinci MMC/SD/SDIO host driver with mixed PIO/DMA transfer paths, platform-data and DT GPIO support, SDIO IRQ handling, and cpufreq-aware clock retuning.
- Important symbols/config: large register/bitfield block for `DAVINCI_*`; module params `rw_threshold`, `poll_threshold`, `poll_loopcount`, `use_dma`; `struct mmc_davinci_host`; request path `mmc_davinci_request()` -> `mmc_davinci_prepare_data()` -> `mmc_davinci_start_command()`; IRQ handlers `mmc_davinci_irq()` and `mmc_davinci_sdio_irq()`.
- Dependencies: MMC core, DMAengine slave SG, GPIO card-detect/write-protect helpers, clock framework, optional CPUFREQ notifier, platform data `struct davinci_mmc_config`.
- Integration role: standalone legacy MMC host driver, not part of the DW/CQHCI stack. It exposes standard `mmc_host_ops` and handles SoC-specific register protocol directly.
- Risks: dual PIO/DMA path is branchy; FIFO priming, scatterlist iterator use, and timeout/error abort logic are all controller-specific. `calculate_clk_divider()` uses `mmc_pclk` initialized to `0` locally in the open-drain branch, which looks suspicious from the visible code and deserves verification. DMA only works when segment sizes align to `rw_threshold`.
- Study notes: the interrupt handler is the behavioral center. Study version differences (`MMC_CTLR_VERSION_1/2`) and how SDIO interrupt workarounds are applied after data completion.
