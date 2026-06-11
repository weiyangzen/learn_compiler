# Research: sources/bpf-next/drivers/net/can/usb/kvaser_usb/kvaser_usb_leaf.c

Source group: `group-002362-6373b3e46757`
Grouped report: `Docs/researches/groups/group-002362-6373b3e46757_research.md`

## `sources/bpf-next/drivers/net/can/usb/kvaser_usb/kvaser_usb_leaf.c`
- Purpose: backend for older Kvaser Leaf and USBCAN/USBCAN-II families, covering their command formats, error semantics, timestamp quirks, and per-family firmware differences.
- Important protocol surface: `struct kvaser_cmd` multiplexes separate Leaf and USBCAN payload layouts; command sizes are validated against family-specific lookup tables (`kvaser_usb_leaf_cmd_sizes_leaf` / `_usbcan`) before parsing.
- Important symbols: `kvaser_usb_leaf_frame_to_cmd()` serializes classic CAN frames into the compact Leaf/USBCAN wire format; `kvaser_usb_leaf_read_bulk_callback()` handles firmware-inserted zero-length placeholders used to avoid crossing USB max-packet boundaries; `kvaser_usb_leaf_rx_error*()` translate family-specific error/state reports into SocketCAN state transitions.
- Integration role: provides `kvaser_usb_leaf_dev_ops` to the core, selects clock/timestamp config from firmware software options, supports capability discovery for listen-only and berr reporting, and uses delayed work (`chip_state_req_work`) to poll for improved error state because firmware does not always notify recovery.
- Family split: Leaf can expose richer error factors and log-message error frames; USBCAN uses 16-bit timestamps with overflow-extension tracking and often leaves per-channel error attribution to the host by comparing counters.
- Risks/study notes: the protocol parser must honor command alignment placeholders or RX events are lost under load; clock-selection logic is subtle because some Leaf firmware wants 16 MHz-derived bittiming even when timestamps use other frequencies; startup has a `joining_bus` workaround for stale BUS_OFF reports.
