# Research: sources/bpf-next/drivers/net/usb/rndis_host.c

Source group: `group-002712-9c0d4a2b4422`
Grouped report: `Docs/researches/groups/group-002712-9c0d4a2b4422_research.md`

## `sources/bpf-next/drivers/net/usb/rndis_host.c`
- Purpose: generic host-side RNDIS transport for `usbnet`-based USB NICs, including Microsoft ActiveSync-style quirks and a few vendor variants.
- Important symbols: `rndis_command()` is the core control-plane RPC loop; `rndis_query()` wraps OID queries; `generic_rndis_bind()` performs CDC bind, RNDIS init, medium checks, MAC discovery, and packet-filter enable; `rndis_rx_fixup()`/`rndis_tx_fixup()` translate between Ethernet frames and `rndis_data_hdr`; `rndis_status()` handles notification URBs; `rndis_info`/`rndis_poll_status_info`/`zte_rndis_info` select behavior bits.
- Dependencies: heavy use of `usbnet`, CDC control messaging (`USB_CDC_SEND_ENCAPSULATED_COMMAND` / `GET_ENCAPSULATED_RESPONSE`), `rndis_host.h` message layouts/OIDs, and `cdc_state` stored in `dev->data`.
- Integration role: exported helpers (`rndis_status`, `rndis_command`, `generic_rndis_bind`, `rndis_unbind`, `rndis_rx_fixup`, `rndis_tx_fixup`) let other USB network drivers reuse the RNDIS protocol implementation; the local `usb_driver` also binds directly to common RNDIS-class interfaces.
- Risks: request/response handling is explicitly not generalized for concurrent callers; control timeouts/retry counts are magic constants; keepalive handling is incomplete (`FIXME`); ActiveSync payload-size quirks are protocol folklore rather than spec-backed; malformed batched RX packets drop the whole skb; ZTE path may randomize locally-administered device MACs.
- Study notes: this file is mostly protocol glue over `usbnet`, not a full standalone NIC driver; the most valuable path to trace is `usbnet_probe()` -> `rndis_bind()` -> `generic_rndis_bind()` -> `rndis_command()`.
