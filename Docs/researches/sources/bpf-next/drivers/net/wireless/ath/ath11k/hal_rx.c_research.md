# Research: sources/bpf-next/drivers/net/wireless/ath/ath11k/hal_rx.c

Source group: `group-002733-c62f790a6ee1`
Grouped report: `Docs/researches/groups/group-002733-c62f790a6ee1_research.md`

## `sources/bpf-next/drivers/net/wireless/ath/ath11k/hal_rx.c`
- **Purpose:** RX-side HAL implementation for REO command construction/parsing, REO queue descriptor setup, buffer-address helpers, WBM/REO error descriptor decoding, and monitor TLV parsing into software PPDU metadata.
- **Important symbols/config:** REO command builders are `ath11k_hal_reo_cmd_queue_stats`, `ath11k_hal_reo_cmd_flush_cache`, and `ath11k_hal_reo_cmd_update_rx_queue`; dispatch happens in `ath11k_hal_reo_cmd_send`. Descriptor utilities include `ath11k_hal_rx_buf_addr_info_set/get`, `ath11k_hal_rx_msdu_link_info_get`, `ath11k_hal_desc_reo_parse_err`, `ath11k_hal_wbm_desc_parse_err`, `ath11k_hal_reo_qdesc_size`, and `ath11k_hal_reo_qdesc_setup`. Monitor parsing is centered on `ath11k_hal_rx_parse_mon_status_tlv()` and `ath11k_hal_rx_parse_mon_status()`.
- **Dependencies/integration:** Uses `hal.h`, `hal_desc.h`, `hal_rx.h`, `hal_tx.h`, `hif.h`, debug helpers, and hardware hooks like `ab->hw_params.hw_ops->mpdu_info_get_peerid` and `ath11k_mac_phy_he_ru_to_nl80211_he_ru_alloc(...)`. Ring access depends on `ath11k_hal_srng_*` APIs from the generic HAL layer.
- **Integration role:** This is where abstract HAL declarations become device-programmed descriptors and parsed completion/status records. It connects REO control flow, RX buffer ownership/RBM routing, and monitor telemetry to higher datapath code.
- **Risks/study notes:** `ath11k_hal_reo_cmd_send()` supports only a subset of declared REO commands and returns `-EOPNOTSUPP` for others. `avail_blk_resource/current_blk_index` is mutable shared REO cache-blocking state, so correctness depends on command/status pairing. Monitor TLV parsing is long and field-heavy; the best study path is PPDU start/end, VHT/HE SIG parsing, then buffer-address extraction helpers. Also note the code normalizes BA window and PN size values before programming descriptors; callers do not program raw hardware values directly.
