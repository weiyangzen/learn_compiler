# Research: sources/bpf-next/drivers/tty/serial/8250/8250_fintek.c

Source group: `group-003377-b8882d8c8a37`
Grouped report: `Docs/researches/groups/group-003377-b8882d8c8a37_research.md`

## `sources/bpf-next/drivers/tty/serial/8250/8250_fintek.c`
- Purpose/integration: Super-I/O helper for Fintek LPC/eSPI UARTs. `fintek_8250_probe()` is called by generic 8250 code, identifies the SIO chip by trying known config ports/keys, matches the UART’s I/O base to a logical device number, then attaches Fintek-specific RS-485 and termios handlers to the existing `uart_8250_port`.
- Important symbols/deps: `struct fintek_8250` stores Super-I/O access context; core helpers are `fintek_8250_enter_key()/exit_key()`, `fintek_8250_check_id()`, `probe_setup_port()`, `fintek_8250_rs485_config()`, and `fintek_8250_set_termios()`. It depends on direct Super-I/O register programming, IRQ type inspection (`irq_get_irq_data()`), and 8250 callback replacement (`set_termios`, `rs485_config`).
- Risks/study notes: probing is invasive and relies on magic key sequences and shared config ports, so mux/ownership issues matter. Baud-rate handling rewrites chip clock selection dynamically and falls back to previous baud if unsupported; RS-485 delays are only valid on some ports/chips, with port 0 treated specially.
