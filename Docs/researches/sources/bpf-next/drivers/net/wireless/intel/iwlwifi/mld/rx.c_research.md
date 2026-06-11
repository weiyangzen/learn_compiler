# Research: sources/bpf-next/drivers/net/wireless/intel/iwlwifi/mld/rx.c

Source group: `group-002812-1184ddbc707f`
Grouped report: `Docs/researches/groups/group-002812-1184ddbc707f_research.md`

## `sources/bpf-next/drivers/net/wireless/intel/iwlwifi/mld/rx.c`
- Purpose: main RX datapath for MPDUs plus monitor-mode PHY/radiotap decoding, PN/duplicate validation, BA timeout upkeep, crypto status mapping, reordering, RXQ sync, and zero-length PSDU reporting.
- Important fast-path pieces: `iwl_mld_rx_mpdu()` validates lengths, fills PHY data, allocates skb, resolves STA/link context, handles CRC/FIFO status, timestamps, crypto, skb construction, timesync interception, reorder, and finally passes frames to mac80211 via `iwl_mld_pass_packet_to_mac80211()`.
- Security/data integrity: `iwl_mld_check_pn()` performs per-queue/TID PN validation for CCMP/GCMP; `iwl_mld_is_dup()` tracks sequence/subframe indices for duplicate suppression and A-MSDU same-PN allowance; `iwl_mld_rx_mgmt_prot()` handles protected beacon/BIGTK verification failures and reports to cfg80211/mac80211.
- Radiotap/monitor role: extensive helpers decode VHT/HE/EHT/UHR-related PHY metadata, including vendor TLVs and optional PTP-derived `mactime`; `iwl_mld_handle_phy_air_sniffer_notif()` pairs PHY-only notifications with later MPDUs or emits zero-length PSDUs via `iwl_mld_no_data_rx()`.
- RXQ synchronization: `iwl_mld_sync_rx_queues()` sends `TRIGGER_RX_QUEUES_NOTIF_CMD` with an internal cookie/payload and waits for per-queue acknowledgements; `iwl_mld_handle_rx_queues_sync_notif()` validates cookie/type and performs queue-specific actions such as `iwl_mld_del_ba()`.
- Risks/study notes: this file is extremely stateful and ABI-sensitive. Correct interpretation of `rate_n_flags`, PHY-notification pairing, padding/crypto stripping, and checksum preservation all affect packet correctness. Monitor mode changes behavior materially, especially around bad frames and radiotap enrichment.
