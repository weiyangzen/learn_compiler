# Research: sources/bpf-next/drivers/tty/serial/8250/8250_aspeed_vuart.c

Source group: `group-003376-275a30622ffc`
Grouped report: `Docs/researches/groups/group-003376-275a30622ffc_research.md`

## `sources/bpf-next/drivers/tty/serial/8250/8250_aspeed_vuart.c`
- **Purpose:** 8250-based driver for Aspeed’s BMC-side virtual UART, including host-facing LPC/SIRQ configuration and custom RX throttling.
- **Important symbols/config:** `struct aspeed_vuart`, sysfs attrs `lpc_address`, `sirq`, `sirq_polarity`, `aspeed_vuart_handle_irq()`, custom startup/shutdown, throttle/unthrottle timer, DT properties like `aspeed,lpc-io-reg`, `aspeed,lpc-interrupts`, `aspeed,sirq-polarity-sense`.
- **Dependencies:** 8250 core, sysfs, DT/regmap/syscon, timer API, optional clock provider, platform resources.
- **Integration role:** Registers a `PORT_ASPEED_VUART` port with custom IRQ handling and exposes policy knobs to userspace for how the host sees the emulated UART on the LPC bus.
- **Risks:** The driver deliberately bypasses normal flip-buffer throttling because hardware can overrun it; custom timer-based unthrottling is subtle. Sysfs writes directly change host-visible routing/polarity.
- **Study notes:** The most distinctive logic is `aspeed_vuart_handle_irq()`, which checks flip-buffer space before draining RX and proactively disables RX interrupts when buffers are full.
