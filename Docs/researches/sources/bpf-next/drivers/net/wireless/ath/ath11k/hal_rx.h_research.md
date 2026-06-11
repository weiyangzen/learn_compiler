# Research: sources/bpf-next/drivers/net/wireless/ath/ath11k/hal_rx.h

Source group: `group-002733-c62f790a6ee1`
Grouped report: `Docs/researches/groups/group-002733-c62f790a6ee1_research.md`

## `sources/bpf-next/drivers/net/wireless/ath/ath11k/hal_rx.h`
- **Purpose:** RX HAL public interface plus monitor-status data model. It defines software-facing structs for parsed PPDU/user status and the TLV layouts consumed by `hal_rx.c`.
- **Important symbols/config:** Public status carriers are `hal_rx_wbm_rel_info`, `hal_sw_mon_ring_entries`, `hal_rx_user_status`, and especially `hal_rx_mon_ppdu_info`, which aggregates parsed PHY/MAC metadata, radiotap-oriented HE/VHT fields, RSSI, peer/TID, and per-user stats. Enums define RX coding/GI/BW/preamble/reception type and monitor completion states.
- **Dependencies/integration:** Depends on `hal_desc.h` types and exports the parser/helper prototypes used by datapath/monitor code. The many `HAL_RX_*` bitfields mirror the TLV structs in this header and are consumed directly by `hal_rx.c`.
- **Risks/study notes:** There is a duplicate prototype for `ath11k_hal_reo_flush_cache_status()`. Several bit definitions appear overloaded or easy to misuse in HE parsing, so the implementation must read them in the right TLV context. This header is the best place to understand what the monitor parser is trying to populate before reading the switch-heavy implementation.
- **Study notes:** Read `hal_rx_mon_ppdu_info` first, then map each major field group to the matching TLV structs (`hal_rx_ppdu_start`, `hal_rx_ppdu_end_user_stats`, `hal_rx_vht_sig_a_info`, `hal_rx_he_sig_*`, `hal_rx_mpdu_info`, `hal_rx_ppdu_end_duration`).
