# Research: sources/bpf-next/drivers/spi/spi-tegra20-sflash.c

Source group: `group-003311-a6c1c1525a31`
Grouped report: `Docs/researches/groups/group-003311-a6c1c1525a31_research.md`

## `sources/bpf-next/drivers/spi/spi-tegra20-sflash.c`
- Purpose: NVIDIA Tegra20 serial-flash-oriented SPI controller driver using interrupt-driven CPU transfers only.
- Important symbols: `struct tegra_sflash_data` tracks command defaults, current transfer position, direction, and completion state. Main path is `tegra_sflash_transfer_one_message()` calling `tegra_sflash_start_transfer_one()` and `tegra_sflash_start_cpu_based_transfer()`.
- Configuration details: fixed tiny FIFO depth (`4` words), no DMA path, per-transfer clock rate adjustment, and manual programming of CPOL/CPHA/CS bits into a single `SPI_COMMAND` register. Runtime flow is chunked into FIFO-sized pieces via `tegra_sflash_calculate_curr_xfer_param()`.
- Dependencies/integration: integrates only as a SPI master with `transfer_one_message`; uses clock/reset APIs, runtime PM, a single IRQ, and OF matching for `nvidia,tegra20-sflash`.
- Risks: CPU/IRQ path is simpler but less scalable for large transfers. Some macros appear stale or inconsistent (`SPI_FIFO_EMPTY` references undefined `SPI_TX_EMPTY`/`SPI_RX_EMPTY` names in this visible file), suggesting legacy carryover even if unused.
- Study notes: compared with Tegra114/QSPI, this is a minimal older controller model: no DMA, smaller FIFO, and simpler message sequencing.
