# Research: sources/bpf-next/drivers/spi/spi-cadence.c

Source group: `group-003302-7ec63dcc1048`
Grouped report: `Docs/researches/groups/group-003302-7ec63dcc1048_research.md`

## `sources/bpf-next/drivers/spi/spi-cadence.c`
- Purpose: Cadence SPI controller driver supporting both host and target mode with interrupt-driven FIFO transfers and runtime PM.
- Important symbols/configuration: `struct cdns_spi` stores register/clock/buffer state; `cdns_spi_init_hw()` resets controller state; `cdns_transfer_one()` primes FIFO and enables IRQ-driven progress; `cdns_spi_irq()` drains RX/fills TX until complete; clock mode/frequency are configured per message/transfer.
- Dependencies: platform resources, two clocks (`pclk`, `ref_clk`), optional reset control, OF properties (`spi-slave`, `num-cs`, `is-decoded-cs`), SPI core host/target APIs, and runtime PM.
- Integration role: standard SPI controller, not SPI-mem. It exposes manual chip-select handling in host mode and `target_abort` in slave mode, and adapts word width support for the `cix,sky1-spi-r1p6` compatible.
- Risks: alignment checks in `cdns_spi_reader()/writer()` only log and return, leaving transfer state partially advanced; interrupt logic depends on TX-overwater/MODF semantics; comments note hardware quirks requiring ER toggles and fixed delays.
- Study notes: the controller is fundamentally FIFO/interrupt based. Probe path differs materially between host and target. FIFO depth is discovered by writing `THLD` max and reading it back.
