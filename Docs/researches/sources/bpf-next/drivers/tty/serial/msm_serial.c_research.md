# Research: sources/bpf-next/drivers/tty/serial/msm_serial.c

Source group: `group-003384-ab721d841f6d`
Grouped report: `Docs/researches/groups/group-003384-ab721d841f6d_research.md`

## `sources/bpf-next/drivers/tty/serial/msm_serial.c`
Purpose: Qualcomm MSM/MSM-UARTDM serial driver supporting classic FIFO mode, UARTDM packed FIFO mode, DMA for RX/TX, console/earlycon, power management, and OPP-based clock-rate selection.

Important symbols/configuration:
- `struct msm_port` wraps `uart_port` with clocks, interrupt mask shadow `imr`, UARTDM version flag, break tracking, and two `struct msm_dma` channels.
- Large register/bitfield block covers both non-DM and UARTDM variants; version enum `UARTDM_1P1..1P4` changes DMA enable bits and transfer rules.
- DMA is first-class: `msm_request_tx_dma()`, `msm_request_rx_dma()`, `msm_handle_tx_dma()`, `msm_start_rx_dma()`, and completion callbacks.
- Baud setup is split between clock-rate choice (`msm_find_best_baud()`, OPP/clk rounding) and hardware divisor encoding (`MSM_UART_CSR`, stale watermark programming).
- RX has three modes: single-char FIFO, UARTDM packed FIFO (`msm_handle_rx_dm()`), and DMA completion path (`msm_complete_rx_dma()`).
- Console/earlycon support covers both `qcom,msm-uart` and `qcom,msm-uartdm`.

Dependencies:
- Serial core, tty flip layer, clk + OPP frameworks, DMAengine plus Qualcomm ADM peripheral config, platform/OF APIs.
- DT compatible data distinguishes UARTDM versions via `msm_uartdm_table`.

Integration role:
- Exposes `ttyMSM*`.
- Probe selects static slot from `msm_uart_ports[]` by DT alias or fallback atomic allocator, sets clocks, OPP table, MMIO base, IRQ, then calls `uart_add_one_port()`.
- PM hooks suspend/resume ports through serial core.

Risks:
- RX/TX paths are highly stateful; DMA, stale-event handling, and interrupt masks interact tightly and are easy to regress.
- `msm_shutdown()` disables only `clk`, not `pclk`, unlike startup/init paths that enable both; power symmetry is non-obvious.
- Some code mixes direct hardware resets with DMA stop/flush sequencing; ordering comments indicate hardware stall hazards.
- Static `slop`/`count` in polling mode are global to the function, not per-port, so concurrent poll use would be questionable.

Study notes:
- Read by mode: startup/baud config, TX selection (PIO vs DMA), RX selection (FIFO/DM/DMA), then IRQ handler.
- The most important design split is classic UART vs UARTDM; many helpers branch on `is_uartdm`.
- `msm_set_baud_rate()` is a key integration point: it reprograms clock/CSR/watermarks, resets hardware, restores interrupts, and re-enables RX/TX.
