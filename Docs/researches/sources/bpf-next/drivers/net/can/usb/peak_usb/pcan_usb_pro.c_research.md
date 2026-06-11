# Research: sources/bpf-next/drivers/net/can/usb/peak_usb/pcan_usb_pro.c

Source group: `group-002363-a6ac78982fb6`
Grouped report: `Docs/researches/groups/group-002363-a6ac78982fb6_research.md`

## `sources/bpf-next/drivers/net/can/usb/peak_usb/pcan_usb_pro.c`
- **Purpose:** Backend for the older multi-channel PCAN-USB Pro family, using a record-based proprietary message format distinct from both classic PCAN-USB and FD/uCAN devices.
- **Important symbols/config:** `struct pcan_usb_pro_interface`, `struct pcan_usb_pro_device`, `struct pcan_usb_pro_msg`, record size table `pcan_usb_pro_sizeof_rec[]`, command helpers (`pcan_msg_*`, `pcan_usb_pro_send_cmd`, `pcan_usb_pro_wait_rsp`), and exported adapter `pcan_usb_pro`.
- **Key logic:** Builds command packets as record lists in a shared buffer; supports synchronous vendor requests, synchronous bulk command/response exchange, timestamp enabling, bitrate caching before bus-on, RX decode for CAN/error/timestamp records, and async restart via bulk URB.
- **Dependencies/integration:** Uses definitions from `pcan_usb_pro.h` and plugs into the generic `peak_usb_core` adapter interface. Shared interface state manages a common timestamp base and open count across two channels.
- **Risks:** Variable record construction uses varargs and manual layout, which is compact but brittle; response matching in `pcan_usb_pro_wait_rsp()` tolerates unwanted records and retries only a small fixed number of times; error-state transitions are partly open-coded instead of using `can_change_state()`.
- **Study notes:** `cached_ccbt` is important: bus-on reuses the last programmed controller timing, so bitrate must be set before activation.
