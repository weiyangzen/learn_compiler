# Research: sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/rtl8192du/trx.c

Source group: `group-002869-60a6ed40fa8e`
Grouped report: `Docs/researches/groups/group-002869-60a6ed40fa8e_research.md`

## `sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/rtl8192du/trx.c`
- Purpose: RTL8192DU transmit descriptor construction and USB endpoint/queue mapping.
- Important symbols/config: `rtl92du_tx_fill_desc()` populates the hardware TX descriptor, handling rate selection, short GI, AMPDU, RTS/CTS, BW/subcarrier settings, encryption type, QoS/RDG, MACID/rate-id, and descriptor checksum. Endpoint logic is split across `_rtl92du_config_out_ep()`, mapping helpers, `rtl92du_endpoint_mapping()`, and `rtl92du_mq_to_hwq()`.
- Dependencies: rtlwifi TX helper macros, mac80211 TX metadata, USB endpoint state in `struct rtl_usb`, and queue/rate constants from common headers plus local `trx.h`.
- Integration role: HAL TX path backend named in `rtl8192du_hal_ops` and USB interface config in `sw.c`.
- Risks: `rtl92du_tx_cleanup()` and `rtl92du_tx_post_hdl()` are effectively no-ops, so any required post-submit cleanup or completion policy must live elsewhere. Descriptor setup is sensitive to band-specific rate floors and aggregation state; mistakes here are packet-format bugs, not just policy issues.
- Study notes: read `rtl92du_tx_fill_desc()` together with the inline bit setters in `trx.h`; then read endpoint mapping bottom-up from `_rtl92du_config_out_ep()` to `rtl92du_endpoint_mapping()`.
