# Research: sources/bpf-next/drivers/spi/spi-zynq-qspi.c

Source group: `group-003312-7ab29a46300f`
Grouped report: `Docs/researches/groups/group-003312-7ab29a46300f_research.md`

## `sources/bpf-next/drivers/spi/spi-zynq-qspi.c`
- Purpose: Xilinx Zynq QSPI `spi-mem` driver using manual FIFO/IRQ sequencing for command, address, dummy, and data phases; supports per-op frequency selection.
- Important symbols/config: controller register map (`CONFIG`, `STATUS`, FIFO TXD variants, `LINEAR_CFG`), IRQ masks, `struct zynq_qspi`, FIFO depth `63`, RX threshold `32`, mem-only interface through `zynq_qspi_mem_ops`.
- Transfer path: `zynq_qspi_exec_mem_op()` asserts chip select, configures clock/mode via `zynq_qspi_config_op()`, then executes command/address/dummy/data as separate FIFO transactions, each waiting on `data_completion` signaled by `zynq_qspi_irq()`.
- Dependencies/integration: platform resources, `pclk` and `ref_clk`, OF property `num-cs`, SPI memory core, no generic `transfer_one` path.
- Risks: address-phase preparation writes into `xqspi->txbuf[i]`, but `txbuf` is not assigned to a dedicated address buffer in this function; after a command phase it points into prior storage, and with no command phase it may be uninitialized. That is the clearest correctness issue in the visible code. Timeouts set `err` but later phases can still run, which complicates failure handling.
- Study notes: this is a phase-by-phase FIFO driver rather than a descriptor engine; dual/quad capabilities are advertised through controller mode bits, but `supports_op()` only explicitly restricts address length to at most 3 bytes.
