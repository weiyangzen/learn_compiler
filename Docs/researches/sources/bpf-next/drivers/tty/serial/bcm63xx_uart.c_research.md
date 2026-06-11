# Research: sources/bpf-next/drivers/tty/serial/bcm63xx_uart.c

Source group: `group-003381-af43651432d7`
Grouped report: `Docs/researches/groups/group-003381-af43651432d7_research.md`

## `sources/bpf-next/drivers/tty/serial/bcm63xx_uart.c`
- Broadcom BCM63xx platform UART driver wired into `uart_ops`, `uart_driver`, platform probe/remove, optional console, and OF earlycon for `"brcm,bcm6345-uart"`.
- Key symbols: `ports[BCM63XX_NR_UARTS]`, register helpers `bcm_uart_readl/writel`, IRQ masks (`UART_RX_INT_MASK`, `UART_TX_INT_MASK`, `UART_EXTINP_INT_MASK`), RX/TX engines (`bcm_uart_do_rx`, `bcm_uart_do_tx`), and termios programming in `bcm_uart_set_termios`.
- Dependencies/integration: Linux serial core, TTY flip buffer APIs, DT alias lookup (`serial`/`uart`), clock lookup (`refclk` or DT clock 0), and console/earlycon helpers.
- Risks/study notes: hard-coded `BCM63XX_NR_UARTS=2` and FIFO size 16; flow control is explicitly noted as untested; `PARODD` handling sets `*_PAREVEN` bits, so odd/even semantics are hardware-specific and worth cross-checking; probe uses `clk_get_rate(clk) / 2`, which is an important hardware assumption.
