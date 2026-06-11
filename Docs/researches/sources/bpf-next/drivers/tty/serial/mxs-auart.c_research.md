# Research: sources/bpf-next/drivers/tty/serial/mxs-auart.c

Source group: `group-003384-ab721d841f6d`
Grouped report: `Docs/researches/groups/group-003384-ab721d841f6d_research.md`

## `sources/bpf-next/drivers/tty/serial/mxs-auart.c`
Purpose: Freescale MXS / STMP / Alphascale ASM9260 application-UART driver with optional DMA, modem-control GPIO integration, and console support.

Important symbols/configuration:
- `struct mxs_auart_port` combines `uart_port`, per-SoC register layout/vendor data, clocks, DMA channels/buffers, GPIO-backed modem control, and flag bits like `MXS_AUART_DMA_ENABLED`, `MXS_AUART_RTSCTS`.
- Register access is abstracted through vendor offset tables (`mxs_stmp37xx_offsets`, `mxs_asm9260_offsets`) and helpers `mxs_read/write/set/clr`.
- DMA is optional and only enabled for certain flow-control cases; TX uses `mxs_auart_dma_tx()`, RX is re-armed through `mxs_auart_dma_prep_rx()` and `dma_rx_callback()`.
- Termios programming in `mxs_auart_settermios()` handles parity, word length, stop bits, CREAD, RTS/CTS, baud divisor encoding, and DMA RX transition.
- Modem signals can come from GPIOs via `serial_mctrl_gpio`; IRQs are requested per GPIO and fed back into serial-core modem-status handlers.
- `ASM9260_AUART` has materially different register offsets/bit names and clocking rules, plus extra clock setup (`mod` and `ahb`).

Dependencies:
- Serial core, tty layer, DMAengine, clk framework, platform/OF APIs, GPIO consumer API, `serial_mctrl_gpio`.
- DT match data picks one of `IMX23_AUART`, `IMX28_AUART`, or `ASM9260_AUART`.

Integration role:
- Registers `ttyAPP*`.
- Probe maps MMIO, gets line number from DT alias, requests the main UART IRQ plus optional GPIO IRQs, initializes vendor register layout, then adds the port.
- Console path uses the same port objects and temporarily ungates/enables the block around writes.

Risks:
- DMA enablement is conditional and constrained by hardware errata/comments; mixing DMA with GPIO-backed RTS/CTS is explicitly warned against and forcibly disabled.
- Probe/remove indexing looks inconsistent: probe stores `auart_port[s->port.line]`, but failure/remove paths reference `pdev->id`; if `pdev->id` differs from alias-derived line, cleanup could target the wrong slot.
- RX DMA callback trusts `AUART_STAT_RXCOUNT_MASK` after DMA completion and pushes raw buffer data without per-byte error inspection.
- Clock lifecycle differs for ASM9260 vs non-ASM parts; non-ASM clocks are obtained but not explicitly enabled in probe, only in startup/console paths.

Study notes:
- Start with the vendor abstraction and devtype checks; that explains why ASM9260 support is interleaved rather than split out.
- The main operational split is PIO vs DMA; `mxs_auart_tx_chars()` and RX setup in `mxs_auart_settermios()` show when the driver switches modes.
- GPIO-backed modem-control support is substantial here and is part of the active interrupt model, not just optional polling.
