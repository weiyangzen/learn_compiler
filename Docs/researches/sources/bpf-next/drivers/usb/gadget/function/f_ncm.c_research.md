# Research: sources/bpf-next/drivers/usb/gadget/function/f_ncm.c

Source group: `group-003416-2bd1f76225cb`
Grouped report: `Docs/researches/groups/group-003416-2bd1f76225cb_research.md`

## `sources/bpf-next/drivers/usb/gadget/function/f_ncm.c`
- Purpose: CDC NCM USB networking function. It exposes an Ethernet-like link over USB and packs/unpacks Ethernet frames into NCM NTBs with optional multi-frame aggregation.
- Core state: `struct f_ncm` embeds `struct gether`, interface IDs, notification endpoint/request state, NDP parser configuration (`ndp16` vs `ndp32`, CRC mode), the active netdev, and TX aggregation state (`skb_tx_data`, `skb_tx_ndp`, timer, datagram count).
- Control plane: `ncm_setup()` handles CDC NCM class requests such as packet filter changes, NTB parameter/size/format queries, and CRC mode selection. `ncm_notify()` / `ncm_do_notify()` / `ncm_notify_complete()` implement asynchronous `NETWORK_CONNECTION` and `SPEED_CHANGE` notifications.
- Data plane TX: `ncm_wrap_ntb()` accumulates Ethernet frames into NTBs, optionally appends CRCs, tracks NDP entries, and flushes either on size/entry limits or `ncm_tx_timeout()`. `package_for_tx()` finalizes NTH/NDP fields and merges the skbs.
- Data plane RX: `ncm_unwrap_ntb()` parses NTH/NDP structures using `struct ndp_parser_opts`, validates bounds/signatures/CRC, supports multiple concatenated NTBs, and emits per-frame skbs into the receive list.
- Integration role: the function has separate control/data interfaces with alternate settings; `ncm_set_alt()` activates notifications and data endpoints, connects/disconnects through `gether_connect()` / `gether_disconnect()`, and resets parser/runtime settings as modes change. Configfs attributes expose MACs, qmult, interface name, and `max_segment_size`.
- Dependencies visible here: USB CDC/NCM descriptor types, `u_ether.h` and `u_ncm.h` for Ethernet gadget integration, configfs helpers, CRC32 utilities, and modern cleanup helpers (`__free`, `scoped_guard`).
- Risks and study notes: the TX flush path intentionally drives `ndo_start_xmit(NULL, ...)`, which the file itself calls out as a layering hack. NTB parsing is bounds-sensitive and format-dependent; `ndp_parser_opts` is central to understanding the 16/32-bit variants. Study `ncm_setup()`, `ncm_wrap_ntb()`, and `ncm_unwrap_ntb()` together, then the bind/set_alt lifecycle.
