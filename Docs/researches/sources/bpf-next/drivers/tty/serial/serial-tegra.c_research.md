# Research: sources/bpf-next/drivers/tty/serial/serial-tegra.c

Source group: `group-003387-bb41c80e4280`
Grouped report: `Docs/researches/groups/group-003387-bb41c80e4280_research.md`

## `sources/bpf-next/drivers/tty/serial/serial-tegra.c`
- Purpose: NVIDIA Tegra high-speed UART driver with mixed PIO/DMA TX/RX paths, per-SoC quirks, runtime baud-clock programming, and platform/DT integration.
- Important symbols/configuration: `struct tegra_uart_chip_data` describes SoC quirks; `struct tegra_uart_port` holds port state, register shadows, DMA channels/buffers, flow-control state, baud-tolerance tables, and PIO/DMA mode flags. `tegra*_uart_chip_data` tables select behavior from DT compatible strings.
- Key mechanics: `tegra_uart_hw_init()` resets the block, configures FIFO thresholds, programs a default baud so RX DMA can start, then enables interrupts; TX dynamically chooses PIO or DMA based on size/alignment; RX DMA is terminated and drained on timeout/EORD interrupts; baud-rate programming may adjust the parent clock and validate error tolerance.
- Dependencies: serial core, 8250 register definitions, DMA engine, clk/reset frameworks, OF, platform bus, tty flip helpers.
- Integration role: full UART implementation for Tegra SoCs, registered as `ttyTHS*`, with the serial core providing TTY plumbing and this file handling hardware-specific details.
- Risks: DMA and PIO paths interleave in the IRQ handler and rely on shadow-register coherence; RX handling temporarily toggles RTS around DMA termination, which is sensitive to flow-control expectations; some cleanup paths partially duplicate clock disable/free logic; `request_irq()` is used directly in startup rather than devm-managed IRQ tied to probe.
- Study notes: the main control flow is `probe` → `uart_add_one_port` → `startup` → `tegra_uart_hw_init`; for runtime, focus on `tegra_uart_isr()`, `tegra_uart_start_next_tx()`, and RX DMA completion/termination helpers.
