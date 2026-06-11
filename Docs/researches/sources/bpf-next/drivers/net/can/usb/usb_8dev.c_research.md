# Research: sources/bpf-next/drivers/net/can/usb/usb_8dev.c

Source group: `group-002363-a6ac78982fb6`
Grouped report: `Docs/researches/groups/group-002363-a6ac78982fb6_research.md`

## `sources/bpf-next/drivers/net/can/usb/usb_8dev.c`
- **Purpose:** Driver for the “8 devices” USB2CAN converter, with separate bulk endpoints for command and data and a fixed-size binary frame format.
- **Important symbols/config:** Endpoint enum `usb_8dev_endpoint`, command enum `usb_8dev_cmd`, frame structs (`usb_8dev_tx_msg`, `usb_8dev_rx_msg`, `usb_8dev_cmd_msg`), private state `struct usb_8dev_priv`, and constants for device status/error codes.
- **Key logic:** Synchronous command path is mutex-protected and validates fixed start/end markers; open command pushes manual bittiming and mode flags; RX path decodes either CAN frames or device error/status frames into SocketCAN SKBs; TX path uses preindexed echo contexts and USB bulk URBs.
- **Dependencies/integration:** Standard USB CAN netdev implementation with SocketCAN error-frame reporting and `can_berr_counter` support. Probe also validates the USB product string, not just VID/PID.
- **Risks:** RX path assumes packets are concatenated fixed-size `usb_8dev_rx_msg` records; write-complete callback increments TX packet counters even when `urb->status` is nonzero; command responses are rigidly checked (`num_bytes_read == 16`, markers, `opt1 == 0`), so minor firmware variation would fail hard.
- **Study notes:** One-shot mode is implemented by setting `USB_8DEV_DISABLE_AUTO_RESTRANS`; status/error frames also refresh cached TX/RX error counters used by `ndo_get_berr_counter`.
