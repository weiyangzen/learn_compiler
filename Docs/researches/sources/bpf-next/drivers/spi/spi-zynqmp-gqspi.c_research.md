# Research: sources/bpf-next/drivers/spi/spi-zynqmp-gqspi.c

Source group: `group-003312-7ab29a46300f`
Grouped report: `Docs/researches/groups/group-003312-7ab29a46300f_research.md`

## `sources/bpf-next/drivers/spi/spi-zynqmp-gqspi.c`
- Purpose: Xilinx ZynqMP / Versal generic QSPI `spi-mem` driver using a command generator FIFO, optional RX DMA, runtime PM, and tap-delay tuning based on bus frequency.
- Important symbols/config: large GQSPI register set (`CONFIG`, `ISR/IER/IDR`, `GEN_FIFO`, DMA destination registers, tap-delay registers), `struct zynqmp_qspi`, `enum mode_type` (`IO` vs `DMA`), `qspi_platform_data` quirk flag for Versal tap-delay handling.
- Transfer path: `zynqmp_qspi_exec_op()` locks `op_lock`, configures speed, manually asserts/deasserts CS via GENFIFO setup/hold entries, and runs command/address/dummy/data phases. TX is CPU-pushed into TX FIFO; RX can use DMA for aligned buffers of at least 8 bytes, otherwise IO mode drains RX FIFO in IRQ context.
- Dependencies/integration: SPI memory core, DMA mapping API, PM runtime/system sleep, clock framework, firmware interface `zynqmp_pm_set_tapdelay_bypass()` for non-Versal tap-delay control, OF matches for `"xlnx,zynqmp-qspi-1.0"` and `"xlnx,versal-qspi-1.0"`.
- Risks: `zynqmp_qspi_init_hw()` programs CPHA/CPOL from `ctlr->mode_bits` (capabilities) rather than an actual device mode, and `zynqmp_qspi_config_op()` only updates speed, so clock phase/polarity handling is worth auditing; the partial-tail branch in `zynqmp_qspi_filltxfifo()` looks suspicious because `count` is incremented after zeroing `bytes_to_transfer`; there is no explicit `supports_op()` filter, so operation validation is mostly delegated to generic SPI-mem/core expectations and the execution path itself.
- Study notes: the core abstraction is GENFIFO programming plus a separate RX DMA engine. The driver also uses autosuspend and re-enables clocks in runtime resume, so power-management behavior is a first-class part of the implementation.
