# Research: sources/bpf-next/drivers/tty/serial/sh-sci.c

Source group: `group-003388-0c8666129489`
Grouped report: `Docs/researches/groups/group-003388-0c8666129489_research.md`

## `sources/bpf-next/drivers/tty/serial/sh-sci.c`
Purpose: main Renesas/SuperH SCI/SCIF/SCIFA/SCIFB/HSCIF serial driver. It supports many register layouts and SoC families through data-driven register maps, optional DMA, platform/OF probing, console/earlycon, runtime PM, reset control, and multi-IRQ or muxed-IRQ hardware.

Important symbols/configuration:
- Core register enum `SCSMR`..`SEMR` and many bit definitions cover the common SCI-family programming model.
- `sci_port_params[]` is the central hardware description table. Each entry specifies register offsets/sizes, FIFO depth, overrun/error handling, and sample-rate mask for a register type such as `SCIx_SH4_SCIF_REGTYPE` or `SCIx_HSCIF_REGTYPE`.
- `sci_ports[SCI_NPORTS]` is the global port table; `SCI_PUBLIC_PORT_ID()` maps private `BIT(7)`-tagged RSCI types back to `PORT_GENERIC` for serial core exposure.
- Optional features are widely Kconfig-gated: `CONFIG_SERIAL_SH_SCI_DMA`, `CONFIG_SERIAL_SH_SCI_CONSOLE`, `CONFIG_SERIAL_SH_SCI_EARLYCON`, `CONFIG_SUPERH`, `CONFIG_SERIAL_RSCI`.

Dependencies and integration:
- Depends on serial core, clk/reset/runtime PM, OF matching, GPIO modem-control helpers (`serial_mctrl_gpio.h`), and external RSCI data from `rsci.h`.
- OF probe path uses `struct sci_of_data` tables (`of_sci_match[]`) to preload `params`, `ops`, and `uart_ops`; non-DT path probes register maps from `plat_sci_port`.
- Exports common helpers via namespace `"SH_SCI"`: `sci_port_enable/disable`, `sci_startup`, `sci_shutdown`, `sci_scbrr_calc`, `sci_pm`, `sci_request_port`, `sci_release_port`, `sci_config_port`, `sci_verify_port`.

Key flow:
- Low-level access is abstracted through `sci_serial_in/out()` using per-reg size and `regshift`.
- TX/RX/error handling is split across `sci_transmit_chars()`, `sci_receive_chars()`, `sci_handle_errors()`, `sci_handle_fifo_overrun()`, `sci_handle_breaks()`, plus IRQ dispatchers for split or muxed interrupt topologies.
- `sci_set_termios()` is a major control point: it computes framing, chooses the best clock source and divisor/sampling-rate combination, programs optional BRG/HSSRR blocks, sets flow control, initializes pins, and recalculates DMA receive timing.
- DMA path overlays the PIO path rather than replacing it: `sci_request_dma()`, `sci_dma_tx_work_fn()`, RX double-buffer submission, timeout hrtimer, and fallback-to-PIO logic are interwoven with normal interrupt handling.

Risks/quirks:
- Very stateful: clocks, resets, runtime PM, DMA channels, IRQ muxing, and earlycon reuse all intersect. The earlycon handoff logic around `sci_ports[0]`, `sci_uart_earlycon`, and alias remapping is particularly fragile.
- Register semantics vary materially by IP type. Many helpers branch on `PORT_SCI` vs SCIF family or on `params->overrun_mask == SCIFA_ORER`; bugs here can silently break only some SoCs.
- Several timeout paths intentionally downgrade from DMA to PIO; correctness depends on careful lock discipline and IRQ reenabling.
- `sci_request_irq()` allocates per-IRQ strings with `kasprintf()` and deduplicates muxed/shared IRQ numbers manually; cleanup symmetry matters.

Study notes:
- This file is best read in layers: register-map table, raw register access, common TX/RX/error paths, DMA overlay, termios/clock math, then probe/console/earlycon.
- `sci_port_params[]` plus `sci_set_termios()` explain most hardware-specific behavior.
- `sci_probe_single()` shows how alias IDs, IRQ layouts, FIFO trigger defaults, and clock setup become a live `uart_port`.
