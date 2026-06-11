# Research: sources/bpf-next/drivers/net/can/usb/ucan.c

Source group: `group-002363-a6ac78982fb6`
Grouped report: `Docs/researches/groups/group-002363-a6ac78982fb6_research.md`

## `sources/bpf-next/drivers/net/can/usb/ucan.c`
- **Purpose:** Independent driver for Theobroma Systems UCAN protocol v3 devices. It is not part of PEAK; it implements its own control protocol, USB framing, and TX-completion model.
- **Important symbols/config:** Protocol version gates (`UCAN_PROTOCOL_VERSION_MIN/MAX`), control commands (`UCAN_COMMAND_*`), mode bits (`UCAN_MODE_*`), message structs (`ucan_message_in/out`, `ucan_can_msg`), `struct ucan_priv`, and URB/context management helpers.
- **Key logic:** Probe validates interface shape, protocol version, and device info before allocating a `candev`; open allocates TX context slots and all RX URBs, starts the device via control transfer, and submits RX URBs; TX path allocates a per-frame URB and tracks echo slots until an explicit device TX-complete message arrives.
- **Dependencies/integration:** Uses standard SocketCAN helpers plus USB control/bulk APIs. Device capability discovery populates `struct can_bittiming_const` at runtime from firmware-reported limits.
- **Risks:** TX queue flow control depends on device-reported `tx_fifo` and explicit completion messages; malformed completion echo IDs are handled, but protocol/firmware bugs here directly affect queue recovery. RX parsing relies on 4-byte alignment rules in device framing.
- **Study notes:** Error reporting is device-generated as CAN error frames on the IN endpoint; the driver optionally suppresses non-state-changing error frames when berr reporting is disabled in `ctrlmode`.
