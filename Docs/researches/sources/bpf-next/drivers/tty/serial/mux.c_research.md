# Research: sources/bpf-next/drivers/tty/serial/mux.c

Source group: `group-003384-ab721d841f6d`
Grouped report: `Docs/researches/groups/group-003384-ab721d841f6d_research.md`

## `sources/bpf-next/drivers/tty/serial/mux.c`
Purpose: PA-RISC serial MUX driver for HP server console hardware, implemented as a polling UART driver with optional console support.

Important symbols/configuration:
- `struct mux_port` is tiny: `uart_port` plus `enabled`.
- MMIO layout is fixed by `MUX_OFFSET`, `MUX_LINE_OFFSET`, `IO_DATA_REG_OFFSET`, and `IO_DCOUNT_REG_OFFSET`.
- Hardware protocol is unusual: reads from the data register can return status markers (`MUX_STATUS`, `MUX_EOFIFO`, `MUX_BREAK`) rather than raw bytes.
- There is no hardware interrupt path; `mux_poll()` timer periodically invokes `mux_read()` and `mux_write()` on enabled ports.
- `get_mux_port_count()` inspects PA-RISC IODC data and overrides K-class built-in hardware to one connected port.

Dependencies:
- Serial core, tty flip layer, PA-RISC platform APIs (`parisc_device`, `pdc_iodc_read`, driver tables).
- Console support under `CONFIG_SERIAL_MUX_CONSOLE`.

Integration role:
- Registers `ttyB*` with `uart_register_driver()` on first detected device.
- Probes both built-in and generic parisc MUX devices, intentionally ordering built-in detection first.
- Starts a global timer only if at least one port was detected.

Risks:
- Polling-only design means latency and throughput are bounded by `MUX_POLL_DELAY`; no interrupt-driven backpressure.
- Many uart_ops are stubs (`set_termios`, stop/start tx/rx, break control, resource request/release), reflecting console-first support only.
- Global `port_cnt`/`mux_ports[]` bookkeeping is simple but removal compacts nothing; ordering assumptions matter when multiple devices exist.
- `mux_console_write()` writes directly through port 0 without serial-core locking.

Study notes:
- This is intentionally limited hardware support; treat it as a polled console/TTY bridge rather than a feature-complete UART.
- Data framing is hardware-specific and encoded in the high nibble of reads; `mux_read()` is the core logic worth understanding.
- Probe/remove are tied to parisc device identity tables rather than OF/platform matching.
