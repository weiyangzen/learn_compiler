# Research: sources/bpf-next/drivers/staging/greybus/uart.c

Source group: `group-003318-d5c8a114359b`
Grouped report: `Docs/researches/groups/group-003318-d5c8a114359b_research.md`

## `sources/bpf-next/drivers/staging/greybus/uart.c`
- Purpose: Greybus generic UART driver exposing a `ttyGB*` tty and forwarding data/control/status over Greybus UART operations.
- Key symbols: `struct gb_tty` holds tty port state, FIFO, flow-control credits, runtime-PM state, and serial control lines; request handlers process RX data, serial-state, and receive-credit events; `gb_uart_tx_write_work()` drains the FIFO according to firmware credits; tty ops cover termios, modem control, break, throttling, ioctl wait paths, and close/shutdown.
- Dependencies/integration: depends on Greybus UART protocol, tty core, tty_port lifecycle, IDR minor allocation, kfifo buffering, workqueues, and gbphy runtime PM; probe creates a connection, initializes line coding/control defaults, enables RX, and registers a tty device node.
- Risks/study notes: credit accounting is central and easy to get wrong; `gb_uart_wait_for_all_credits()` imposes a 10s close-time timeout; receive path updates `ctrlin` but visible async icount maintenance is limited in the shown code; disconnect handling relies on `disconnected`, wakeups, and `tty_port_tty_vhangup()` to unwind waiters/users cleanly.
