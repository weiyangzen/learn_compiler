# Research: sources/bpf-next/drivers/tty/mxser.c

Source group: `group-003374-441932b2f89c`
Grouped report: `Docs/researches/groups/group-003374-441932b2f89c_research.md`

## `sources/bpf-next/drivers/tty/mxser.c`
- Purpose: MOXA Smartio/Industio multiport serial driver for PCI UART-based boards, including support for MOXA “MUST” enhanced UART variants and RS-232/422/485 mode control.
- Important symbols/configuration: PCI ID table encodes port counts and `MXSER_HIGHBAUD`; `struct mxser_board` owns IRQ/vector/MUST identity and flexible array of `mxser_port`; `struct mxser_port` stores UART register shadow state, FIFO thresholds, modem counters, and tty port state. Numerous `MOXA_MUST_*` definitions describe enhanced-bank registers and interrupt semantics.
- Dependencies: PCI, tty core, legacy UART register programming (`inb`/`outb` against `serial_reg.h` offsets), shared IRQ handling, kfifo-backed transmit buffers, and optional vendor-specific op-mode ioctl path.
- Integration role: `mxser_probe()` allocates a board, requests I/O regions, initializes each UART, requests the shared IRQ, and registers tty devices. `mxser_activate()` programs the UART on open. Runtime flow is classic interrupt-driven serial: RX via `mxser_receive_chars*()`, TX via `mxser_transmit_chars()`, modem-status via `mxser_check_modem_status()`, and configuration through `mxser_change_speed()` plus serial ioctls.
- Risks: enhanced MUST bank switching is stateful and easy to misuse; helpers carefully save/restore LCR/EFR context. Interrupt handling loops with `MXSER_ISR_PASS_LIMIT` to avoid livelock, but repeated IRQ storms are still a concern. `mxser_tx_empty()` returns the negation of `UART_LSR_TEMT` despite its name, so callers must be read carefully; `mxser_wait_until_sent()` compensates by looping while that helper reports busy.
- Study notes: separate the generic UART path from the MUST-specific extensions. The main architectural split is “standard 16550-like serial driver” plus a vendor banked-register layer that adds larger FIFOs, software-flow-control offload, and per-port op-mode control.
