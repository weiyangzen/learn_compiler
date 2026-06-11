# Research: sources/bpf-next/drivers/tty/serial/milbeaut_usio.c

Source group: `group-003383-efe26ac21a60`
Grouped report: `Docs/researches/groups/group-003383-efe26ac21a60_research.md`

## `sources/bpf-next/drivers/tty/serial/milbeaut_usio.c`
- Purpose: Socionext Milbeaut USIO UART driver with separate RX/TX IRQs, FIFO control, optional automatic flow control, console support, and earlycon.
- Important symbols: global `mlb_usio_ports[]`, per-port IRQ table `mlb_usio_irq[][]`, `mlb_usio_ops`, RX/TX handlers `mlb_usio_rx_chars()` / `mlb_usio_tx_chars()`, startup/shutdown, console helpers.
- Dependencies/configuration: Platform/DT driver for `"socionext,milbeaut-usio-uart"`, clock supplied via `devm_clk_get()`, port index taken from DT `"index"`, optional DT boolean `"auto-flow-control"`.
- Integration role: Probe maps MMIO, enables clock, stores separate RX/TX IRQ numbers, fills static `uart_port`, and registers it. Startup requests both IRQs, resets SCR/SSR/FCR/FBYTE state, and enables FIFO-backed RX/TX operation.
- Risks: `remove()` indexes `mlb_usio_ports` with `pdev->id`, while probe chooses line from DT `"index"`; mismatch is possible if platform IDs do not align. RX loop bounds and error handling are somewhat ad hoc (`max_count` starts at 2, then may be replaced by FIFO level). Driver uses a static port array with no explicit duplicate-index protection.
- Study notes: This hardware exposes separate TX and RX interrupts and a word-addressed register block; several register accesses mix `readb`/`writew`, so tracing width expectations matters when debugging.
