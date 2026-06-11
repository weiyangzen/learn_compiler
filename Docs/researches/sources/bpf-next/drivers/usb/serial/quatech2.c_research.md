# Research: sources/bpf-next/drivers/usb/serial/quatech2.c

Source group: `group-003457-fc869dd70d99`
Grouped report: `Docs/researches/groups/group-003457-fc869dd70d99_research.md`

## `sources/bpf-next/drivers/usb/serial/quatech2.c`
- Purpose: driver for 2nd-gen Quatech multiport USB serial adapters that multiplex all ports over one shared bulk-in and one shared bulk-out path.
- Important symbols: `qt2_serial_private` holds the shared read URB and current muxed port; `qt2_port_private` holds per-port write URB, shadow modem/line status, and locking; `qt2_device_details[]` maps product IDs to port counts; `qt2_process_read_urb()` parses the device’s in-band escape/control protocol.
- Configuration/protocol: vendor control requests (`QT2_GET_SET_UART`, `QT_SET_GET_REGISTER`, `QT2_GET_SET_QMCR`, `QT2_FLUSH_DEVICE`) implement UART config, modem control, RS232 mode, and flushes. Baud is converted through `calc_baud_divisor()` against `MAX_BAUD_RATE`.
- Dependencies/integration: plugs into usb-serial core via custom `open/close/write/write_room/set_termios/tiocm*` and custom attach/release logic. Read data is demultiplexed in software and pushed to tty flip buffers.
- Risks: the read path depends on exact parsing of escaped control bytes and `QT2_CHANGE_PORT`; malformed packets can mis-route data or lose status. Only one write URB exists per port, so throughput/backpressure is coarse. The shared read URB means mux state bugs affect all ports.
- Study notes: compare with `ssu100.c` for older Quatech protocol; focus on the in-band framing rules (`QT2_CONTROL_BYTE`, `QT2_CONTROL_ESCAPE`) and the shadow LSR/MSR update flow.
