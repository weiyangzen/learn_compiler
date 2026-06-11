# Research: sources/bpf-next/drivers/spi/spi-omap2-mcspi.c

Source group: `group-003307-7df4d193bf6a`
Grouped report: `Docs/researches/groups/group-003307-7df4d193bf6a_research.md`

## `sources/bpf-next/drivers/spi/spi-omap2-mcspi.c`
- Purpose: full-featured OMAP2/OMAP4/AM654 McSPI controller driver supporting host and target mode, PIO and DMA transfers, per-chipselect context, runtime PM, and optional multi-channel mode.
- Important symbols/config: `struct omap2_mcspi`, `struct omap2_mcspi_cs`, `struct omap2_mcspi_dma`, `omap2_mcspi_transfer_one()`, `omap2_mcspi_prepare_message()`, FIFO control via `omap2_mcspi_set_fifo()`, and DT match configs carrying `regs_offset`/`max_xfer_len`.
- Dependencies/integration: standard SPI controller path (`transfer_one`, `prepare_message`, `can_dma`, `set_cs`, `target_abort`), Linux DMAEngine, runtime PM, pinctrl sleep/default states, DT properties like `ti,spi-num-cs`, `ti,pindir-d0-out-d1-in`, and `spi-slave`.
- Risks: transfer logic is complex and stateful, especially DMA RX length reduction, turbo mode handling, and FORCE-bit chip-select restoration across single vs multi mode. Multi-mode enablement is deliberately strict and message-wide; a single incompatible transfer disables it. Suspend/resume depends on shadow register state in linked `ctx.cs` entries.
- Study notes: the key execution chain is `prepare_message()` -> `setup_transfer()` -> `transfer_one()` -> PIO or DMA backend. For debugging, track `chconf0`, `chctrl0`, and runtime-PM boundaries together.
