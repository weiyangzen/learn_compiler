# Research: sources/bpf-next/drivers/spi/spi-tegra20-slink.c

Source group: `group-003311-a6c1c1525a31`
Grouped report: `Docs/researches/groups/group-003311-a6c1c1525a31_research.md`

## `sources/bpf-next/drivers/spi/spi-tegra20-slink.c`
- Purpose: NVIDIA Tegra20/Tegra30 SLINK SPI master driver with both CPU and DMA transfer paths.
- Important symbols: `struct tegra_slink_data` mirrors the later Tegra SPI drivers: DMA channels/buffers, packed-mode bookkeeping, cached command registers, and threaded IRQ completions. `tegra_slink_prepare_message()` preloads mode/CS state; `tegra_slink_transfer_one()` executes one transfer at a time.
- Configuration details: packed mode is supported for 8/16-bit words; DMA/PIO selection is based on computed FIFO word count vs `SLINK_FIFO_DEPTH` (`32`). SoC data currently only exposes a `cs_hold_time` capability bit, though it is not visibly used in the shown code.
- Dependencies/integration: uses OPP rate scaling (`dev_pm_opp_set_rate(speed * 4)`), runtime PM, reset control, named DMA channels `rx`/`tx`, threaded IRQs, and OF match data for Tegra20 vs Tegra30.
- Risks: DMA error path in `handle_dma_based_xfer()` calls `reset_control_assert()` twice rather than assert/deassert, which looks suspicious in the visible code. Driver uses manual DMA buffer packing/unpacking and therefore is sensitive to BPW alignment logic.
- Study notes: this is effectively an older sibling of `spi-tegra114.c`, with similar architecture but different register layout and rate-control model.
