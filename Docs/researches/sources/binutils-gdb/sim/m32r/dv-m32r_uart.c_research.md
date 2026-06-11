# Research: sources/binutils-gdb/sim/m32r/dv-m32r_uart.c

Source group: `group-000622-08ee947958c3`
Grouped report: `Docs/researches/groups/group-000622-08ee947958c3_research.md`

## `sources/binutils-gdb/sim/m32r/dv-m32r_uart.c`
Purpose: UART hardware model that bridges guest MMIO reads/writes to either a socket-backed serial transport or host stdio fallback.

Important symbols/configuration: `m32r_uart_io_write_buffer` sends bytes written to `UART_OUTCHAR_ADDR`; if `dv_sockser_status(sd)` reports disconnected, it writes to simulator stdout, otherwise it uses `dv_sockser_write_buffer`. `m32r_uart_io_read_buffer` reads from `UART_INCHAR_ADDR` via `sim_io_poll_read` or `dv_sockser_read`, and synthesizes a two-byte status value at `UART_STATUS_ADDR` using `UART_INPUT_READY`/`UART_OUTPUT_READY` and optional `UART_INPUT_READY0` inversion. `dv_m32r_uart_descriptor` registers `"m32r_uart"`.

Dependencies: simulator core/hardware APIs plus `dv-sockser.h` for socket serial transport and `dv-m32r_uart.h` for register addresses/bit definitions.

Integration role: provides console/serial I/O for m32r board simulations. It attaches via the generic hardware tree and exposes board-specific UART registers.

Risks: the device state struct is empty, so there is no emulated FIFO or control state. Writes assume full success unless the socket layer returns `< 0`; partial writes are not represented. Reads ignore `nr_bytes` and often return fixed-size transfers (1 or 2 bytes). Status-register packing is slightly opaque because readiness polarity is compile-time configurable.

Study notes: the fallback policy matters: with no socket peer, guest UART I/O talks directly to host stdin/stdout, making this device part of the simulator UX as much as hardware emulation.
