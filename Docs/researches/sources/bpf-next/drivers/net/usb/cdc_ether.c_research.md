# Research: sources/bpf-next/drivers/net/usb/cdc_ether.c

Source group: `group-002707-ff9f4d2ab892`
Grouped report: `Docs/researches/groups/group-002707-ff9f4d2ab892_research.md`

## `sources/bpf-next/drivers/net/usb/cdc_ether.c`

Purpose: generic CDC Ethernet/MDLM/RNDIS-adjacent binding layer for usbnet devices using CDC descriptors, plus large blacklist/whitelist matching.

Important symbols/configuration: `usbnet_generic_cdc_bind()` parses CDC headers, resolves control/data interfaces, applies RNDIS/ActiveSync/Wireless/Novatel heuristics, claims the data interface, discovers endpoints, and overrides ethtool ops; `usbnet_cdc_update_filter()` sends `USB_CDC_SET_ETHERNET_PACKET_FILTER`; `usbnet_cdc_status()` handles `NETWORK_CONNECTION` and `SPEED_CHANGE` notifications; ZTE quirks are split into `usbnet_cdc_zte_bind`, `usbnet_cdc_zte_rx_fixup`, and `usbnet_cdc_zte_status`.

Dependencies: usbnet core, CDC parsing structures, USB class control transfers, optional RNDIS-related class-code detection guarded by `CONFIG_USB_NET_RNDIS_HOST`.

Integration role: provides exported helper functions reused by other drivers and also registers the generic `cdc_ether` usbnet driver; the ID table is as important as the code because it routes many devices away from this driver toward specialized ones.

Risks: descriptor parsing is intentionally permissive to tolerate broken firmware, so matching logic is quirk-heavy; wrong interface claims or bad fallback on malformed unions can misbind devices; blacklist ordering in `products[]` is crucial.

Study notes: separate “library” functions (`usbnet_generic_cdc_bind`, `usbnet_cdc_unbind`, `usbnet_cdc_status`) from the actual driver table; most maintenance risk sits in descriptor quirks and match ordering, not packet framing.
