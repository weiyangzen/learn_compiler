# Research: sources/bpf-next/drivers/usb/serial/omninet.c

Source group: `group-003455-91499aa0f6ab`
Grouped report: `Docs/researches/groups/group-003455-91499aa0f6ab_research.md`

## `sources/bpf-next/drivers/usb/serial/omninet.c`

Purpose: driver for ZyXEL omni.net devices using a fixed 64-byte proprietary bulk protocol with a 4-byte header and a single logical serial port.

Important symbols/configuration:
- `struct omninet_header` documents the on-wire framing: sequence, payload length, status/handshake byte, pad.
- `struct omninet_data` stores only `od_outseq`, the transmit sequence number.
- `omninet_calc_num_ports()` remaps bulk-out endpoint usage so the driver uses only the second bulk-out endpoint and exposes one tty port.
- `omninet_process_read_urb()` strips the 4-byte header and forwards up to `oh_len` bytes to tty.
- `omninet_prepare_write_buffer()` reads from the generic write FIFO, prepends the protocol header, and always returns `64` bytes.

Dependencies/integration role:
- Relies on usb-serial generic write/read machinery via `.process_read_urb` and `.prepare_write_buffer`.
- Uses kfifo-backed port write FIFO and tty flip-buffer APIs.

Risks:
- The handshake/status byte `oh_xxx` is poorly understood; TX hard-codes `0x03`.
- Read side trusts a minimal subset of header semantics and does not validate sequence numbers.
- Write path always emits 64-byte transfers, so understanding host/device padding expectations is essential if modifying protocol behavior.

Study notes:
- This is a concise example of adapting usb-serial generic infrastructure to a framed transport without implementing custom open/close/write URB management.
- The comment block above `struct omninet_header` is the key protocol reference in this file.
