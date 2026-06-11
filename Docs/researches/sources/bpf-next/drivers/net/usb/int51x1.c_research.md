# Research: sources/bpf-next/drivers/net/usb/int51x1.c

Source group: `group-002708-3770ce1aa27a`
Grouped report: `Docs/researches/groups/group-002708-3770ce1aa27a_research.md`

## `sources/bpf-next/drivers/net/usb/int51x1.c`
- Purpose: usbnet mini-driver for Intellon INT51X1 powerline adapters using a proprietary 2-byte frame length header.
- Important symbols/configuration: `INT51X1_HEADER_SIZE` is prepended on TX and interpreted on RX. `int51x1_bind()` fetches the MAC address from device offset `3`, adjusts `hard_header_len`, recomputes `hard_mtu`, installs custom `netdev_ops`, then lets usbnet discover endpoints.
- Data path details: `int51x1_tx_fixup()` ensures headroom/tailroom, prefixes little-endian frame length, and pads so device-side USB framing requirements are met, including explicit ZLP-related handling when payload size aligns with `maxpacket`. `int51x1_rx_fixup()` strips the trailing length-derived framing by reading a 16-bit value from the last two bytes and trimming the skb.
- Dependencies/integration: built almost entirely on usbnet helpers (`usbnet_probe`, `usbnet_get_endpoints`, `usbnet_open/stop/start_xmit`, `usbnet_cdc_update_filter`), with only framing fixups and bind customization implemented locally.
- Risks: RX trusts the trailing 16-bit length and immediately `skb_trim()`s without explicit sanity against current skb length beyond the initial header pull, so malformed devices/URBs could produce odd trims. TX mutates `skb->data` with `memmove()` when room exists, which is valid but subtle and worth reviewing if later changes touch head/tail accounting.
- Study notes: this is a good reference for a very small usbnet framing driver: local responsibilities are only bind-time MAC/header setup and symmetric TX/RX framing adaptation.
