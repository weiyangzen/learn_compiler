# Research: sources/bpf-next/drivers/usb/serial/io_edgeport.c

Source group: `group-003452-a7bcce2aae51`
Grouped report: `Docs/researches/groups/group-003452-a7bcce2aae51_research.md`

## `sources/bpf-next/drivers/usb/serial/io_edgeport.c`
- Purpose: full driver for Edgeport and EPiC multiport USB serial adapters, including descriptor discovery, optional firmware download/E2PROM update, IOSP protocol handling, per-port tty operations, and credit-based transmit scheduling.
- Important symbols/configuration: device ID tables for 2/4/8-port Edgeport and EPiC devices; `struct edgeport_serial` for device-wide state; `struct edgeport_port` for per-port state; `struct TxFifo`; `enum RXSTATE`; `divisor_table`; module firmware declarations for `edgeport/*.fw`.
- Dependencies: `io_edgeport.h` product metadata, `io_ionsp.h` multiplexing protocol, `io_16654.h` UART register definitions, USB firmware/ihex helpers, generic USB-serial modem-counter helpers (`usb_serial_generic_tiocmiwait`, `usb_serial_generic_get_icount`).
- Integration role: the driver multiplexes all ports over shared bulk/interrupt endpoints using IOSP headers. Interrupt URBs deliver `RxBytesAvail` and per-port `TxCredits`; bulk-in carries framed data/status; bulk-out carries either port payload or command URBs. `edge_startup()` also decides between EPiC descriptor-based initialization and legacy descriptor + firmware download flows.
- Risks: transmit reliability depends on credit accounting and queue discipline. In `send_more_port_data()`, bytes are removed from the FIFO before `usb_submit_urb()`, and submit failure logs data loss rather than requeueing. Close/break paths block with timeout loops (`block_until_tx_empty`, `block_until_chase_response`), which can delay teardown. Much behavior is gated by firmware-reported EPiC capabilities, so host/device drift can change semantics.
- Study notes: `edge_open()` waits for an `IOSP_STATUS_OPEN_RSP` before considering the port live, then allocates a per-port TX FIFO sized to `maxTxCredits`. `change_port_settings()` maps termios to UART register writes and IOSP flow-control commands. Non-EPiC devices may receive application firmware and boot ROM updates at attach time, so probe behavior is materially more complex than a normal USB-serial driver.
