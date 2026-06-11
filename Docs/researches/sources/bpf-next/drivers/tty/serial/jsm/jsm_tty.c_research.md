# Research: sources/bpf-next/drivers/tty/serial/jsm/jsm_tty.c

Source group: `group-003383-efe26ac21a60`
Grouped report: `Docs/researches/groups/group-003383-efe26ac21a60_research.md`

## `sources/bpf-next/drivers/tty/serial/jsm/jsm_tty.c`
- Purpose: `uart_ops`/TTY glue for JSM multiport serial boards. It bridges Linux serial core to board-specific firmware ops in `struct board_ops`, manages per-channel open/close, RX delivery, carrier state, and queue-based flow control.
- Important symbols: `jsm_ops`, `jsm_tty_init()`, `jsm_uart_port_init()`, `jsm_remove_uart_port()`, `jsm_input()`, `jsm_carrier()`, `jsm_check_queue_flow_control()`, global `linemap` for serial line allocation.
- Dependencies/configuration: Relies heavily on `ch->ch_bd->bd_ops` callbacks such as `uart_init`, `param`, `assert_modem_signals`, `copy_data_from_queue_to_uart`, `disable_receiver`, `enable_receiver`. Uses tty flip-buffer APIs and serial core `uart_add_one_port()`.
- Integration role: Board init allocates `struct jsm_channel`, maps UART address windows, then registers `uart_port`s. RX data is staged in driver-owned ring buffers (`ch_rqueue`, `ch_equeue`) and drained into tty buffers by `jsm_input()`.
- Risks: `jsm_tty_open()` overwrites `channel->ch_flags = 0` after using `CH_OPENING`, so any concurrently meaningful flags would be lost. Error-queue allocation failure leaks earlier `ch_rqueue`. `jsm_tty_tx_empty()` always reports empty. Line allocation uses a global bitmap with no visible locking. `jsm_input()` dereferences `uart_port.state->port`/`tty` assuming a live state.
- Study notes: Flow control logic is notable: below 256 bytes free it either disables RX interrupts (`CRTSCTS`) or emits repeated XOFF (`IXOFF`); above half-queue free it reenables RX or sends XON.
