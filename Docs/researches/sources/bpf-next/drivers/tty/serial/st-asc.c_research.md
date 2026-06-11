# Research: sources/bpf-next/drivers/tty/serial/st-asc.c

Source group: `group-003388-0c8666129489`
Grouped report: `Docs/researches/groups/group-003388-0c8666129489_research.md`

## `sources/bpf-next/drivers/tty/serial/st-asc.c`
Purpose: driver for STMicroelectronics ASC UARTs, including FIFO-based TX/RX, optional hardware flow control, optional manual RTS via GPIO+pinctrl, console and poll support, and OF-based port discovery.

Important symbols/configuration:
- `struct asc_port` extends `uart_port` with RTS GPIO, clock, pinctrl states, and two booleans: `hw_flow_control` and `force_m1`.
- Hardware interface uses `ASC_BAUDRATE`, `ASC_TXBUF`, `ASC_RXBUF`, `ASC_CTL`, `ASC_INTEN`, `ASC_STA`, `ASC_TIMEOUT`, reset registers, and a small set of dummy error bits layered onto RX data (`ASC_RXBUF_DUMMY_*`) so the generic serial helpers can treat line-status and RXBUF state uniformly.
- Driver-level limits: `ASC_FIFO_SIZE = 16`, `ASC_MAX_PORTS = 8`.

Dependencies and integration:
- Uses serial core, OF alias lookup, pinctrl, GPIO descriptors, and clock framework.
- Probe flow is straightforward: resolve `asc_port` slot from DT alias, initialize MMIO/IRQ/clock/pinctrl state in `asc_init_port()`, then `uart_add_one_port()`.
- Console uses the same global `asc_ports[]` array indexed by alias-derived line.

Key flow:
- TX path computes hardware room with `asc_hw_txroom()` and fills FIFO via `asc_transmit_chars()`.
- RX path loops while `ASC_STA_RBF` is set, merges status from `ASC_STA` and `ASC_RXBUF`, handles break/frame/parity/overrun, and pushes through `uart_insert_char()`.
- `asc_set_termios()` is the central configuration routine: it selects frame format, stop bits, parity, hardware flow control, baud mode, timeout, read/ignore masks, and dynamically switches pinctrl/GPIO handling for RTS when CRTSCTS changes.

Risks/quirks:
- RTS handling is stateful and runtime-reconfigurable: toggling between hardware CTS/RTS and manual RTS can acquire or release a GPIO and change pinctrl state inside `asc_set_termios()`.
- Parity-error handling intentionally ignores the parity bit in some 8-bit modes because the datasheet marks it undefined there.
- `asc_startup()` transmits pending chars before enabling RX interrupts, which is unusual but intentional.
- Power-management off path explicitly clears `ASC_CTL_RUN` under port lock before disabling the clock; that is the closest thing to a hardware shutdown.

Study notes:
- This driver is a good example of blending UART core logic with pinctrl/GPIO policy.
- `asc_set_termios()` and `asc_receive_chars()` are the two most informative functions for understanding hardware capabilities and error semantics.
