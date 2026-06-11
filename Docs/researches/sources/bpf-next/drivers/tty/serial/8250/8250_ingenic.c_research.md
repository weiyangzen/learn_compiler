# Research: sources/bpf-next/drivers/tty/serial/8250/8250_ingenic.c

Source group: `group-003377-b8882d8c8a37`
Grouped report: `Docs/researches/groups/group-003377-b8882d8c8a37_research.md`

## `sources/bpf-next/drivers/tty/serial/8250/8250_ingenic.c`
- Purpose/integration: platform/OF driver for Ingenic SoC UARTs plus earlycon support. It customizes serial register access, clocks, FIFO sizes, and modem-control semantics while still registering a normal 8250 port.
- Important symbols/deps: `struct ingenic_uart_config` provides per-compatible FIFO and TX load sizes; `ingenic_uart_serial_out()/serial_in()` inject SoC behavior such as `UART_FCR_UME`, timeout IRQ enable via IER, and modem-mode bits in MCR. `ingenic_uart_probe()` gets `"module"` and `"baud"` clocks, enables them, maps MMIO, loads OF match data, then calls `serial8250_register_8250_port()`. Early console paths (`OF_EARLYCON_DECLARE`) program divisors directly and handle the JZ4750 clock divide-by-2 quirk.
- Risks/study notes: clocking is central; earlycon reads `/ext/clock-frequency` from FDT and later runtime uses clock framework rates. The custom `serial_in/out` deliberately mask non-16550 bits from higher layers, which is important if debugging feature visibility.
