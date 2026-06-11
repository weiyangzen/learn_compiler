# Research: sources/bpf-next/drivers/tty/serial/imx_earlycon.c

Source group: `group-003382-f391d794ea72`
Grouped report: `Docs/researches/groups/group-003382-f391d794ea72_research.md`

## `sources/bpf-next/drivers/tty/serial/imx_earlycon.c`
- Purpose: minimal early console for i.MX UART before the full driver is available.
- Important symbols/config: only `URTX0`, `IMX21_UTS`, `UTS_TXFULL`; setup entrypoint `imx_console_early_setup`; OF registrations for `fsl,imx6q-uart` and `fsl,imx21-uart`.
- Dependencies: earlycon framework, `uart_console_write()`, relaxed MMIO accessors. No clock, IRQ, DMA, or tty runtime logic is present here.
- Integration role: installs `con->write` so boot-time printk can busy-wait on TX FIFO space and write bytes directly to the mapped UART.
- Risks: transmit-only and polling-only. It assumes `membase` is valid and the UART is already sufficiently usable; there is no register reprogramming, error handling, or synchronization beyond spin-waiting for FIFO space.
- Study notes: this is intentionally tiny; it mirrors the full driver’s console putchar logic but strips everything down to “wait until not full, write byte”.
