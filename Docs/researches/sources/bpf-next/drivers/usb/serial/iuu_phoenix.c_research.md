# Research: sources/bpf-next/drivers/usb/serial/iuu_phoenix.c

Source group: `group-003453-49278706e13f`
Grouped report: `Docs/researches/groups/group-003453-49278706e13f_research.md`

## `sources/bpf-next/drivers/usb/serial/iuu_phoenix.c`
- Purpose: USB serial driver for the Infinity USB Unlimited Phoenix smartcard reader. It manages a custom UART-over-USB command protocol, card reset/status polling, clock generator programming, LEDs, VCC switching, and tty integration.
- Important symbols/configuration:
  - `struct iuu_private` holds device state: lock, modem-status emulation, reset/poll counters, TX staging buffers, VCC, overclock factor, clock frequency.
  - Module params: `boost`, `clockmode`, `cdmode`, `xmas`, `vcc_default`.
  - Probing allocates per-port buffers and exposes sysfs `vcc_mode`.
  - TTY/modem control: `iuu_tiocmset()` uses RTS as a reset trigger; `iuu_tiocmget()` reports emulated card-detect/modem lines.
  - Core async loop:
    - `iuu_rxcmd()` sends `IUU_UART_RX`.
    - `read_rxcmd_callback()` submits bulk read.
    - `iuu_uart_read_callback()` interprets returned length/status, triggers reads, status polls, reset, or buffered writes.
    - `read_buf_callback()` forwards payload to tty.
  - Hardware control helpers: `iuu_reset()`, `iuu_status()`, `iuu_led()`, `iuu_clk()`, `iuu_uart_on/off()`, `iuu_uart_baud()`, `iuu_vcc_set()`.
  - `iuu_open()` runs a required control message (`SOUP` macro), turns on UART, sets clock/baud policy, configures card-detect mapping, flushes, and starts the RX polling loop.
  - `iuu_set_termios()` supports speed/parity/stop-bit changes via `iuu_uart_baud()` and rewrites tty termios to the actual supported subset.
- Dependencies:
  - Protocol constants from `iuu_phoenix.h`.
  - usb-serial URBs, tty flip buffer, kernel random for LED “xmas” mode.
- Integration role:
  - More than a plain serial driver: it is a smartcard-reader control stack tunneled through tty semantics and serial-control APIs.
  - Uses continuous host-driven polling rather than passive URB streaming.
- Risks:
  - State machine is callback-heavy and fragile: write/read/status/reset decisions are interleaved in `iuu_uart_read_callback()`.
  - Several operations ignore submit return values or continue after errors.
  - Device protocol is opaque and command-coded; correctness depends on exact byte sequences.
  - Uses shared `write_urb` for many non-data command sequences, so ordering assumptions are tight.
  - `boost`/`clockmode` can overclock card timing; misconfiguration may cause subtle hardware failures rather than clean software errors.
- Study notes:
  - Read with `iuu_phoenix.h` open; constants are mandatory to understand command streams.
  - The driver is best understood as a polled command interpreter, not a normal UART.
  - `cdmode` and `vcc_mode` are user-facing policy knobs layered over proprietary status/control semantics.
