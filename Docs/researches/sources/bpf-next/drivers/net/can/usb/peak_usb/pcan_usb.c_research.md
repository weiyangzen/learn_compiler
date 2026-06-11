# Research: sources/bpf-next/drivers/net/can/usb/peak_usb/pcan_usb.c

Source group: `group-002363-a6ac78982fb6`
Grouped report: `Docs/researches/groups/group-002363-a6ac78982fb6_research.md`

## `sources/bpf-next/drivers/net/can/usb/peak_usb/pcan_usb.c`
- **Purpose:** Device-specific backend for the original single-channel PEAK PCAN-USB. It translates between Linux CAN/netdev operations and this adapter’s bulk-command/bulk-data USB protocol.
- **Important symbols/config:** Endpoint IDs (`PCAN_USB_EP_*`), command layout/IDs (`PCAN_USB_CMD_*`), timestamp conversion constants (`PCAN_USB_TS_*`), error/status bits, `struct pcan_usb`, `struct pcan_usb_msg_context`, and the exported adapter descriptor `pcan_usb`.
- **Key logic:** `pcan_usb_send_cmd()` / `pcan_usb_wait_rsp()` do synchronous command traffic; `pcan_usb_set_bittiming()` packs SJA1000-style BTR0/BTR1; `pcan_usb_decode_*()` parses mixed USB record streams into CAN frames, error frames, bus-state updates, and timestamp sync; `pcan_usb_encode_msg()` builds outbound USB CAN records.
- **Dependencies/integration:** Sits under the generic `peak_usb_core` layer via callback hooks in `const struct peak_usb_adapter pcan_usb`; uses CAN core helpers (`alloc_can_skb`, `alloc_can_err_skb`, `can_change_state`, `can_bus_off`) and shared timestamp helpers from `pcan_usb_core.c`.
- **Risks:** Parsing is pointer-arithmetic heavy and correctness depends on repeated bounds checks; error-state handling depends on cached `bec` values from separate bus-event packets; channel ID getter returns only `args[0]` despite `u32` API; restart is split across async URB + timer, so ordering bugs would be subtle.
- **Study notes:** The protocol multiplexes data frames and “internal” records in the same buffer; only the first record timestamp in a packet is 16-bit, later ones can be 8-bit deltas.
