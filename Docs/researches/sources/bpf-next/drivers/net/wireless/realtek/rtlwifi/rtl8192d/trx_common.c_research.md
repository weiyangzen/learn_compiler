# Research: sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/rtl8192d/trx_common.c

Source group: `group-002867-134cb7c3da8b`
Grouped report: `Docs/researches/groups/group-002867-134cb7c3da8b_research.md`

## `sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/rtl8192d/trx_common.c`
Purpose: shared RX descriptor parsing, PHY-status interpretation, smoothed RSSI/EVM tracking, and minimal generic descriptor set/get helpers.

Important symbols/configuration: `_rtl92d_query_rxphystatus()` converts PHY status into `rtl_stats`; `_rtl92d_translate_rx_signal_stuff()` correlates descriptors with 802.11 headers to decide BSSID/self/beacon relevance; `rtl92d_rx_query_desc()` fills `ieee80211_rx_status`. Descriptor mutation/inspection is centralized in `rtl92d_set_desc()` and `rtl92d_get_desc()`.

Dependencies/integration: depends on descriptor bit helpers from `trx_common.h`, stats smoothing state in `rtlpriv->stats`, and rate/signal helper functions from the broader rtlwifi core. This is the common RX/TX descriptor bridge reused by transport-specific code.

Risks/study notes: signal-strength computation differs sharply between CCK and OFDM/HT packets. `rx_status->signal` is derived from `recvsignalpower + 10`, so users comparing it with `signalstrength`/`rx_pwdb_all` need to distinguish raw dBm-like and scaled values.
