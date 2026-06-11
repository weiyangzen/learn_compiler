# Research: sources/bpf-next/drivers/tty/serial/8250/8250_loongson.c

Source group: `group-003377-b8882d8c8a37`
Grouped report: `Docs/researches/groups/group-003377-b8882d8c8a37_research.md`

## `sources/bpf-next/drivers/tty/serial/8250/8250_loongson.c`
- Purpose/integration: platform driver for Loongson UARTs with optional fractional divisors and inverted modem signal semantics, registered as MEM-mapped fixed 16550A ports.
- Important symbols/deps: per-compatible `struct loongson_uart_ddata` supplies `has_frac`, `mcr_invert`, and `msr_invert`; `serial_fixup()` applies those inversions on every `UART_MCR`/`UART_MSR` access. `loongson_frac_get_divisor()/set_divisor()` implement DLF-backed fractional baud programming, and probe wires in clk/reset management before `serial8250_register_8250_port()`.
- Risks/study notes: `loongson_serial_out()` appears to pass a shifted byte offset into `serial_fixup()`, while `serial_fixup()` switches on unshifted UART register numbers; from the visible code that means MCR inversion on writes may not trigger once `regshift` is applied. Suspend/resume also conditionally disables the clock only for non-console or console-suspend cases.
