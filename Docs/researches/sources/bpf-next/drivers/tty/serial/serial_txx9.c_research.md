# Research: sources/bpf-next/drivers/tty/serial/serial_txx9.c

Source group: `group-003388-0c8666129489`
Grouped report: `Docs/researches/groups/group-003388-0c8666129489_research.md`

## `sources/bpf-next/drivers/tty/serial/serial_txx9.c`
Purpose: Linux `uart_driver` for Toshiba TX39/TX49 on-chip SIO blocks, with optional PCI support for TC86C001 and optional serial console/polling paths. It binds the hardware to the serial core through `struct uart_ops serial_txx9_pops` and manages a static `serial_txx9_ports[UART_NR]` table.

Important symbols/configuration:
- Register map and bitfields are fully local: `TXX9_SILCR`, `SIDICR`, `SIDISR`, `SIFCR`, `SIFLCR`, `SIBGR`, FIFO sizes `TXX9_SIO_TX_FIFO=8`, `TXX9_SIO_RX_FIFO=16`.
- Naming/major/minor depend on `CONFIG_SERIAL_TXX9_STDSERIAL`; console support depends on `CONFIG_SERIAL_TXX9_CONSOLE`; polling on `CONFIG_CONSOLE_POLL`; PCI support on `CONFIG_PCI`.
- `UPF_TXX9_HAVE_CTS_LINE` and `UPF_TXX9_USE_SCLK` are driver-private flag aliases layered onto generic `uart_port.flags`.

Dependencies and integration:
- Heavily uses serial core helpers: `uart_get_divisor`, `uart_get_baud_rate`, `uart_update_timeout`, `uart_insert_char`, `uart_handle_break`, `uart_handle_sysrq_char`, `uart_add_one_port`, `uart_suspend_port`, `uart_resume_port`.
- Platform integration is via `platform_driver serial_txx9_plat_driver`; PCI integration is separate under `ENABLE_SERIAL_TXX9_PCI`.
- `early_serial_txx9_setup()` seeds `serial_txx9_ports[]` before full driver registration, which is relevant for boot console/board code.

Key flow:
- `serial_txx9_initialize()` soft-resets FIFOs, sets FIFO interrupt thresholds, applies a default 8N1 framing, selects clock source, and programs an initial divisor.
- RX path is interrupt-driven via `serial_txx9_interrupt()` and `receive_chars()`, which also handles break/parity/frame/overrun accounting and temporary ignore-mask adjustment after overrun.
- TX path is minimalist: `start_tx()` only enables `TIE`; `transmit_chars()` pushes up to TX FIFO capacity with `uart_port_tx_limited()`.

Risks/quirks:
- Hardware-specific reset timing workaround is embedded in `serial_txx9_initialize()` for TX4925 bus-error behavior.
- `serial_txx9_stop_rx()` only alters `read_status_mask`; it does not disable hardware RX interrupts directly, so behavior depends on higher-level masking logic.
- Resource handling is split between memory-mapped and port-I/O modes; correct `iotype`, `mapbase`, and `UPF_IOREMAP` flags are critical.
- `serial_txx9_config_port()` returns early for console line after resource request, so console initialization path differs from normal ports.

Study notes:
- Good example of an older serial-core driver with static port inventory and board-supplied `uart_port` templates.
- Compare its IRQ/status clearing model with newer drivers: it clears interrupt status by masking bits in `SIDISR` after RX/TX work, not by reading a dedicated ack register.
