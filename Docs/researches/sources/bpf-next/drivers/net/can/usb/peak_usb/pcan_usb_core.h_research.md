# Research: sources/bpf-next/drivers/net/can/usb/peak_usb/pcan_usb_core.h

Source group: `group-002363-a6ac78982fb6`
Grouped report: `Docs/researches/groups/group-002363-a6ac78982fb6_research.md`

## `sources/bpf-next/drivers/net/can/usb/peak_usb/pcan_usb_core.h`
- **Purpose:** Public internal header for the PEAK USB driver family. It defines device IDs, shared structs, adapter callback ABI, and shared helper prototypes.
- **Important symbols/config:** Product IDs, `PCAN_USB_MAX_RX_URBS`, `PCAN_USB_MAX_TX_URBS`, `PCAN_USB_MAX_CHANNEL`, `PCAN_USB_MAX_CMD_LEN`; `struct peak_usb_adapter`, `struct peak_time_ref`, `struct peak_tx_urb_context`, `struct peak_usb_device`.
- **Dependencies/integration:** This is the contract between the generic core and each device-specific backend. Each backend exports a `const struct peak_usb_adapter` and fills the callback table plus endpoint/buffer/timestamp metadata.
- **Risks:** `peak_usb_adapter` is effectively an internal ABI: field semantics must stay aligned across all family drivers. `ep_msg_out` is sized for `PCAN_USB_MAX_CHANNEL == 2`, so wider multi-channel hardware would need header changes.
- **Study notes:** `peak_usb_device` embeds `struct can_priv` first, matching common SocketCAN allocation patterns; state flags distinguish physical connection from started/open state.
