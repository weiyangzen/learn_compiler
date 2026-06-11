# Research: sources/bpf-next/drivers/usb/serial/io_ionsp.h

Source group: `group-003452-a7bcce2aae51`
Grouped report: `Docs/researches/groups/group-003452-a7bcce2aae51_research.md`

## `sources/bpf-next/drivers/usb/serial/io_ionsp.h`
- Purpose: protocol definition for IOSP, the multiplexed host<->device serial protocol shared by the Edgeport driver and peripheral firmware.
- Important symbols: `struct int_status_pkt`; framing macros like `IOSP_BUILD_DATA_HDR1/2`, `IOSP_GET_HDR_PORT`, `IOSP_GET_HDR_DATA_LEN`, `IOSP_GET_STATUS_CODE`; command builders `MAKE_CMD_WRITE_REG`, `MAKE_CMD_EXT_CMD`; command codes `IOSP_CMD_*`; status/response codes `IOSP_STATUS_*`, `IOSP_EXT_STATUS_*`; flow-control bitmasks `IOSP_RX_FLOW_*` and `IOSP_TX_FLOW_*`.
- Dependencies: uses `MAX_RS232_PORTS` from `io_edgeport.h`; consumed heavily by `io_edgeport.c`.
- Integration role: this is effectively the ABI between the Linux driver and Edgeport firmware. It defines the shared endpoint multiplexing scheme, interrupt-pipe credit reporting, UART register write commands, flow-control commands, open/close/chase/break requests, and inbound modem/line-status notifications.
- Risks: comments explicitly state the definitions “MUST be kept in sync.” Any mismatch in header encoding, length interpretation, or status numbering breaks runtime communication. The 12-bit 0-based length encoding and compact command/status overlays are efficient but easy to mis-handle.
- Study notes: the interrupt packet is little-endian and separate from the bulk protocol because flow-control state is used to decide when bulk reads/writes are safe. `IOSP_STATUS_OPEN_RSP` is especially important because it seeds initial modem status and per-port transmit-credit size.
