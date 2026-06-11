# Research: sources/bpf-next/drivers/spi/spi-axiado.c

Source group: `group-003301-eca559b1f21e`
Grouped report: `Docs/researches/groups/group-003301-eca559b1f21e_research.md`

## `sources/bpf-next/drivers/spi/spi-axiado.c`
- Purpose: Linux SPI host driver for the Axiado AX3000 controller, with both normal `spi_controller` transfers and `spi-mem` direct ops. It is platform/DT-driven and manages clocks plus runtime PM.
- Key symbols: `ax_spi_init_hw()` programs CR1/CR2/CR3/SCDR/interrupt registers; `ax_transfer_one()` drives FIFO-based async transfers; `ax_spi_irq()` completes TX/RX using `AX_SPI_IVR_MTCV` and `AX_SPI_IVR_RFFV`; `ax_spi_mem_exec_op()` implements a polling-style `spi-mem` path; `ax_spi_mem_adjust_op_size()` limits mem payload by FIFO minus protocol overhead.
- State model: `struct ax_spi` tracks MMIO base, clocks, FIFO depth, current transfer buffers/counters, and two separate RX word-unpacking states, one for `spi-mem` polling and one for IRQ-driven controller transfers.
- Dependencies/integration: uses Linux SPI core, `spi-mem`, platform resources, IRQs, clocks, DT `num-cs`, and runtime PM. Probe wires `prepare_message`, `transfer_one`, `set_cs`, PM hooks, and `mem_ops`.
- Risks: `ax_spi_chipselect()` ignores `is_high` and only rewrites the target-select bits, so assert/deassert semantics are not explicit. `ax_spi_config_clock_mode()` ends by unconditionally writing `0x03` to `AX_SPI_CR1`, which appears to override the CPOL/CPHA computation. `ax_spi_process_rx_and_finalize()` only decrements `avail_bytes` when a new 32-bit word is first fetched, so newly staged bytes can remain buffered and not fully drained in the same call.
- Study notes: the driver assumes an 8-bit logical stream on top of a 32-bit RX FIFO. The IRQ path is designed around “discard vs copy” accounting, and the `spi-mem` path is separate enough that bugs may not reproduce across both APIs.
