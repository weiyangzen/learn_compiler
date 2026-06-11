# Research: sources/bpf-next/drivers/net/wireless/purelifi/plfxlc/usb.c

Source group: `group-002847-d808875440a5`
Grouped report: `Docs/researches/groups/group-002847-d808875440a5_research.md`

## `sources/bpf-next/drivers/net/wireless/purelifi/plfxlc/usb.c`
- Purpose: pureLiFi USB bus driver and runtime transport; handles probe/disconnect, firmware download sequencing, bulk RX/TX URBs, per-station data queues, timers, suspend/resume, and reset recovery.
- Important symbols: USB ID table, `probe`/`disconnect`, `plfxlc_usb_wreq/_async`, RX URB lifecycle (`alloc_rx_urb`, `rx_urb_complete`, `plfxlc_usb_enable_rx`), TX completion `plfxlc_tx_urb_complete`, queue scheduler `plfxlc_send_packet_from_data_queue`.
- Dependencies/integration: depends on USB core, mac80211-facing `plfxlc_mac_*`, chip layer controls, firmware helpers, and protocol constants from `usb.h`/`intf.h`.
- Risks/study notes: `plfxlc_usb_wreq_async()` ignores `usb_req_id` and sends the raw caller buffer instead of a wrapped `plf_usb_req`, unlike synchronous `plfxlc_usb_wreq()`; several error paths remap any USB bulk error to `-ENOMEM`; RX completion path mixes transport status messages and full frames based on `actual_length`.
