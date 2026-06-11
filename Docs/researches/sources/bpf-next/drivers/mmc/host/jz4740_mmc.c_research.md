# Research: sources/bpf-next/drivers/mmc/host/jz4740_mmc.c

Source group: `group-002318-2827c0881e4e`
Grouped report: `Docs/researches/groups/group-002318-2827c0881e4e_research.md`

## `sources/bpf-next/drivers/mmc/host/jz4740_mmc.c`
- Purpose: MMC/SD controller driver for Ingenic JZ47xx/X1000 SoCs, supporting both PIO and DMA paths with a small threaded-IRQ-driven state machine.
- Important symbols: `struct jz4740_mmc_host` tracks controller version, request state, IRQ mask, timeout timer, SG iterator, and DMA channels; the request flow is split across `jz4740_mmc_request()`, hard IRQ `jz_mmc_irq()`, and threaded worker `jz_mmc_irq_worker()`.
- Configuration and version handling: `enum jz4740_mmc_version` gates IMASK/IREG width, integrated DMA register usage on JZ4780+, low-power mode tuning, and clock-rate quirks such as capping JZ4760 to 24 MHz.
- Dependencies: MMC core hooks (`request`, `pre_req`, `post_req`, `set_ios`, SDIO IRQ, voltage switch), DMAengine SG mapping, regulators, pinctrl PM, DT match data, and GPIO-backed card-detect/write-protect helpers.
- Integration role: this is a standalone platform driver that parses DT/MMC properties, acquires DMA channels opportunistically, registers a threaded IRQ, and exposes a conventional `mmc_host_ops` implementation to the core.
- Risks/study notes: timeout handling mixes polling and interrupt wakeups via `host->waiting` and a timer bit, so ordering bugs would be subtle; DMA descriptors are prepared either in `pre_req` or on-demand, making `host_cookie` transitions important; the PIO data paths assume word-oriented FIFO semantics and include an explicit workaround for “one word more in the fifo”.
