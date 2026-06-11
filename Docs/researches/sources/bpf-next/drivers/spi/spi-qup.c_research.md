# Research: sources/bpf-next/drivers/spi/spi-qup.c

Source group: `group-003308-f7b5f83a18d3`
Grouped report: `Docs/researches/groups/group-003308-f7b5f83a18d3_research.md`

## `sources/bpf-next/drivers/spi/spi-qup.c`
- Purpose: Qualcomm QUP SPI master driver supporting FIFO, block, and DMA/BAM modes with IRQ-driven completion, clock/ICC scaling, runtime PM, and OF-based configuration.
- Important symbols/configuration: `struct spi_qup` holds MMIO, core/interface clocks, ICC path, IRQ, FIFO/block sizes, active transfer bookkeeping, DMA channel configs, and a cached bandwidth vote. Register programming spans QUP core (`QUP_*`) plus SPI-specific registers (`SPI_CONFIG`, `SPI_IO_CONTROL`, error flags).
- Transfer model: `spi_qup_io_prep()` chooses word size and transfer mode: FIFO for small transfers, BAM if the SPI core mapped DMA, else block mode. `spi_qup_io_config()` resets QUP, programs count registers based on mode, configures pack/unpack bits for DMA, SPI mode/loopback/high-speed behavior, and the `QUP_CONFIG_N` bits-per-word field.
- PIO vs DMA: `spi_qup_do_pio()` chunks large transfers into `SPI_MAX_XFER` windows, manipulates QUP state through RESET/RUN/PAUSE, and uses `spi_qup_write()` / `spi_qup_read()` from IRQ service flags. `spi_qup_do_dma()` prepares slave SG DMA descriptors for rx/tx, votes interconnect bandwidth based on transfer speed, and waits on a completion callback from the DMA side.
- Probe/runtime behavior: probe reads FIFO/block sizes from `QUP_IO_M_MODES`, initializes DMA channels if present, resets hardware, enables error interrupts, configures PM autosuspend, and registers the controller. Runtime suspend enables QUP clock auto-gating, disables clocks, and drops ICC bandwidth.
- Risks/study notes: the driver treats QUP v1 specially in several places, especially DMA count programming and error mask setup. State transitions are fragile enough to need retry loops and PAUSE->RESET double writes. DMA eligibility depends on cache alignment and, for v1, transfer length divisibility by block size.
