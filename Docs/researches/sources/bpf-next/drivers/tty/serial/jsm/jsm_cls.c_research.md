# Research: sources/bpf-next/drivers/tty/serial/jsm/jsm_cls.c

Source group: `group-003382-f391d794ea72`
Grouped report: `Docs/researches/groups/group-003382-f391d794ea72_research.md`

## `sources/bpf-next/drivers/tty/serial/jsm/jsm_cls.c`
- Purpose: Classic-board backend for JSM, targeting Exar 654-style UARTs on Digi Classic adapters.
- Important symbols/config: baud table, flow-control programming helpers (`cls_set_*_flow_control`), RX/TX FIFO movement helpers, ISR parser `cls_parse_isr()`, modem parsing, line programming in `cls_param()`, and exported `jsm_cls_ops`.
- Dependencies: `jsm.h`, UART register definitions from `serial_reg.h`, PCI/MMIO byte accessors, tty/serial-core state via `jsm_channel->uart_port`. This file relies on common code to allocate channels, queues, and call backend hooks.
- Integration role: implements the `board_ops` contract for Classic hardware: interrupt service, UART init/off, termios-ish parameter application, modem signal assertion, FIFO flushes, break handling, and queue-to-UART copying.
- Risks: enhanced-register access requires temporarily setting `LCR=0xBF`; mistakes here can program the wrong register bank. RX queue overflow is handled by dropping oldest data intentionally. `cls_parse_modem()` appears to call `uart_handle_dcd_change()` for `UART_MSR_DDSR`/CTS changes, which is suspicious. Interrupt decoding uses `if (isr & mask)` on IIR values that are usually encoded fields, so semantics deserve careful validation.
- Study notes: this backend implements software queues in front of UART FIFOs; read `cls_copy_data_from_uart_to_queue()` and `cls_copy_data_from_queue_to_uart()` before looking at interrupts.
