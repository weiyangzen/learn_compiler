# Research: sources/bpf-next/drivers/mmc/host/sh_mmcif.c

Source group: `group-002326-0d0d3f69ac2e`
Grouped report: `Docs/researches/groups/group-002326-0d0d3f69ac2e_research.md`

## `sources/bpf-next/drivers/mmc/host/sh_mmcif.c`
- Purpose: Renesas/SuperH MMCIF host driver implementing an asynchronous state machine over command/data/stop stages, with optional DMA, threaded IRQ handling, timeout work, runtime PM, and MMC/eMMC-focused capabilities.
- Important symbols: `struct sh_mmcif_host` carries request state (`state`, `wait_for`, `mrq`, `sd_error`, `dma_active`, `timeout_work`). Command encoding is built in `sh_mmcif_set_cmd()`. Top-half entry points are `sh_mmcif_request()` and `sh_mmcif_set_ios()`. Bottom-half progression runs through `sh_mmcif_intr()`, `sh_mmcif_irqt()`, DMA callbacks, and `sh_mmcif_timeout_work()`.
- Configuration: many controller semantics are encoded as register bit macros for `CE_CMD_SET`, interrupt/status bits, and clock control. Platform data can provide OCR, extra caps, DMA slave IDs, and `sup_pclk`. OF match is generic `"renesas,sh-mmcif"`.
- Dependencies: MMC core, DMAengine, runtime PM, clocks, optional slot GPIO/card-detect, platform data, and MMIO register set defined by the MMCIF hardware block. It does not reuse SDHCI.
- Integration role: full custom host controller driver for eMMC-oriented hardware. It translates MMC requests into controller-specific command words and orchestrates PIO or DMA movement with explicit state transitions.
- Risks: concurrency is the main study point. State is split across spinlock-protected fields, a threaded IRQ, delayed timeout work, DMA callbacks, and a mutex. The file itself documents a remove/timeout/free_irq race. DMA fallback tears down both channels on partial failure. Error recovery relies on `sh_mmcif_error_manage()` and forced command-sequence break/reset.
- Study notes: the introductory comment is accurate and worth trusting. Read the driver as a state machine: top-half setup, interrupt or DMA wakeup, stage handler, optional stop command, completion. The command-format helper and `wait_for` enum are the best anchors for understanding control flow.
