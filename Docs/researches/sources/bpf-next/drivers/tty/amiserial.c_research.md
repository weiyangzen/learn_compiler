# Research: sources/bpf-next/drivers/tty/amiserial.c

Source group: `group-003372-22407aa47cf3`
Grouped report: `Docs/researches/groups/group-003372-22407aa47cf3_research.md`

## `sources/bpf-next/drivers/tty/amiserial.c`
Purpose: tty/console driver for the Amiga built-in serial port, adapted from older generic serial code to Amiga-specific hardware registers and interrupts.

Important symbols/configuration: single global `serial_state` holds tty port, xmit ring, counters, modem-control shadows, and divisor state; RX/TX/vertical-blank IRQ handlers are `ser_rx_int`, `ser_tx_int`, `ser_vbl_int`; `change_speed()` programs `amiga_custom.serper`; tty ops cover classic serial behaviors including flow control, modem status, `TIOCMIWAIT`, serial struct ioctls, and optional kernel console (`sercons`) when `CONFIG_SERIAL_CONSOLE` is enabled.

Dependencies: depends on Amiga architecture headers/hardware globals (`amiga_custom`, `ciab`, IRQ IDs), tty core, serial core data structures/constants, platform driver registration, and console framework.

Integration role: registers `ttyS0` at minor 64 and optionally a boot/runtime serial console. It is a standalone legacy serial implementation rather than using `uart_port`/`uart_ops`.

Risks: old-style hand-rolled locking and interrupt masking; global singleton design means only one hardware port; several paths assume `info->tport.tty` is present; uses raw hardware register access and busy waits; error handling around IRQ setup/startup is intricate and permission-dependent (`CAP_SYS_ADMIN` fallback in `rs_startup()`).

Study notes: focus on `rs_startup()/rs_shutdown()`, IRQ handlers, and tty ops table. The code intentionally mirrors historical `serial.c`, so names like `IER`/`MCR` are software emulation, not literal 16550 hardware.
