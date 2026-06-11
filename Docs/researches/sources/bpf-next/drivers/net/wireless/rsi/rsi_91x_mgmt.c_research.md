# Research: sources/bpf-next/drivers/net/wireless/rsi/rsi_91x_mgmt.c

Source group: `group-002910-b4b517340f8a`
Grouped report: `Docs/researches/groups/group-002910-b4b517340f8a_research.md`

## `sources/bpf-next/drivers/net/wireless/rsi/rsi_91x_mgmt.c`
- Purpose: firmware management/control plane. It builds and queues management frames, owns the WLAN firmware-init FSM, and converts mac80211-side events into firmware protocol messages.
- Important symbols/config: static boot parameter blobs (`boot_params_20/40`, `boot_params_9116_20/40`), rate table helper `mcs[]`, defaults in `rsi_set_default_parameters()`, and major request builders like `rsi_load_radio_caps()`, `rsi_set_vap_capabilities()`, `rsi_hal_load_key()`, `rsi_send_auto_rate_request()`, `rsi_send_block_unblock_frame()`, `rsi_send_bgscan_*()`.
- Integration role: `rsi_mgmt_pkt_recv()` is the inbound dispatcher; `rsi_handle_card_ready()` and `rsi_handle_ta_confirm_type()` advance the init FSM from card-ready through EEPROM/boot params/reset/radio caps/BB-RF programming into `rsi_mac80211_attach()`. Runtime control also flows through here for channel/rate/power/PS/WoWLAN/background scan.
- Dependencies: uses firmware protocol structs and constants from `rsi_mgmt.h`, shared state from `rsi_main.h`, boot layout from `rsi_boot_params.h`, and mac80211 callbacks like `ieee80211_scan_completed()`. Outbound management packets are funneled through `rsi_send_internal_mgmt_frame()` into the common TX queues.
- Risks: this file embeds protocol ABI details directly into packed frame construction; any struct/layout mismatch is fatal. Rate-selection logic mixes legacy and HT masks and uses custom sorting/mapping; it is easy to misread and likely sensitive to off-by-one/bitmap conventions. The FSM has many state-conditioned side effects and can fall back to `FSM_CARD_NOT_READY`.
- Study notes: read in order: defaults -> frame builders -> `rsi_handle_card_ready()` -> `rsi_handle_ta_confirm_type()` -> `rsi_mgmt_pkt_recv()`. That sequence explains most device bring-up behavior.
