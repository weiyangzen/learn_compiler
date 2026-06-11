# Research: sources/bpf-next/drivers/tty/serial/clps711x.c

Source group: `group-003381-af43651432d7`
Grouped report: `Docs/researches/groups/group-003381-af43651432d7_research.md`

## `sources/bpf-next/drivers/tty/serial/clps711x.c`
- CLPS711x serial driver exposing two `ttyCL*` ports, split TX/RX IRQ handling, modem-control GPIO support, optional console, and a syscon-backed enable/status path.
- Key symbols: `struct clps711x_port`, `UBRLCR_*` format/baud bits, TX/RX IRQ handlers `uart_clps711x_int_tx/rx`, termios builder `uart_clps711x_set_termios`, and IrDA line-discipline hook `uart_clps711x_set_ldisc`.
- Dependencies/integration: serial core, `regmap` access to CLPS711x syscon (`SYSFLG_OFFSET`, `SYSCON_OFFSET`), DT `syscon` phandle, clock framework, and `serial_mctrl_gpio` for CTS/DSR/CAR/DTR/RTS plumbing.
- Risks/study notes: TX enable is modeled by enabling/disabling the TX IRQ line rather than a hardware TX interrupt bit; `s->tx_enabled` is seeded to `1` before IRQ requests, so startup behavior depends on the initial IRQ state; port enable/disable lives in syscon, not in the UART MMIO block.
