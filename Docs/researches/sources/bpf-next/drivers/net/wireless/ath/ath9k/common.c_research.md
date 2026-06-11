# Research: sources/bpf-next/drivers/net/wireless/ath/ath9k/common.c

Source group: `group-002760-48fa040f2bcd`
Grouped report: `Docs/researches/groups/group-002760-48fa040f2bcd_research.md`

## `sources/bpf-next/drivers/net/wireless/ath/ath9k/common.c`
Holds shared ath9k/ath9k_htc data-plane helpers for RX acceptance/postprocessing, rate/RSSI decoding, channel conversion, stream counting, TX power updates, and crypto key-cache initialization. Central symbols are `ath9k_cmn_rx_accept`, `ath9k_cmn_rx_skb_postprocess`, `ath9k_cmn_process_rate`, `ath9k_cmn_process_rssi`, `ath9k_cmn_get_channel`, and `ath9k_cmn_init_crypto`; the code heavily interprets descriptor status bits and mac80211 flags. It depends on mac80211 frame helpers, hardware channel arrays, regulatory callbacks, and key-cache ops; this is the shared logic that turns hardware RX/TX metadata into mac80211-facing state. Risks cluster around security/error semantics: MIC/keymiss/decrypt handling is subtle, pad stripping assumes even header lengths, and rate decoding depends on exact rate-table alignment.
