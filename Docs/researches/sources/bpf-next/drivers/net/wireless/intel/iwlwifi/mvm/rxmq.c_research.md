# Research: sources/bpf-next/drivers/net/wireless/intel/iwlwifi/mvm/rxmq.c

Source group: `group-002819-a89c4dc15770`
Grouped report: `Docs/researches/groups/group-002819-a89c4dc15770_research.md`

## `sources/bpf-next/drivers/net/wireless/intel/iwlwifi/mvm/rxmq.c`
- Purpose: multi-queue RX datapath for `iwlmvm`. It turns firmware RX descriptors/notifications into `mac80211` frames, adds radiotap metadata, enforces crypto/PN/duplicate checks, handles BA reordering, and supports monitor-mode zero-length PSDU reports.
- Important symbols:
  - `iwl_mvm_rx_mpdu_mq()` is the main RX entrypoint for MPDUs. Its visible flow is: parse descriptor/versioned PHY fields, resolve STA, run `iwl_mvm_rx_crypto()`, fill `ieee80211_rx_status` via `iwl_mvm_rx_fill_status()`, create SKB payload with `iwl_mvm_create_skb()`, reorder via `iwl_mvm_reorder()`, then deliver with `iwl_mvm_pass_packet_to_mac80211()`.
  - `iwl_mvm_check_pn()` does per-TID/per-queue CCMP/GCMP replay protection for non-default RX queues and marks `RX_FLAG_PN_VALIDATED`.
  - `iwl_mvm_rx_crypto()` handles FW-reported crypto state for CCMP/GCMP/TKIP/WEP/ext enc and delegates protected beacon handling to `iwl_mvm_rx_mgmt_prot()`.
  - `iwl_mvm_is_dup()`, `iwl_mvm_reorder()`, `iwl_mvm_release_frames()`, `iwl_mvm_rx_frame_release()`, and `iwl_mvm_rx_bar_frame_release()` implement duplicate suppression and BA reorder-buffer release logic.
  - `iwl_mvm_rx_he()` / `iwl_mvm_rx_eht()` plus the decode helpers map FW PHY metadata into HE/EHT radiotap TLVs and `rx_status` bandwidth/GI/RU fields.
  - `iwl_mvm_rx_monitor_no_data()` reports monitor-mode zero-length PSDU / no-data PHY events.
- Dependencies/configuration:
  - Heavy dependence on `mac80211` types and flags: `ieee80211_hdr`, `ieee80211_rx_status`, radiotap structs, `ieee80211_rx_napi()`, `cfg80211_rx_unprot_mlme_mgmt()`.
  - Depends on firmware ABI details from RX descriptors/bitfields, device-family splits (`AX210`, `BZ`, `9000`), capability checks (`fw_has_api`, `fw_has_capa`), and `mvm` runtime state (`monitor_on`, BAID map, queue sync cookie, PTP/time-sync, MEI scan filter).
  - Concurrency is explicit: RCU for STA/VIF/BAID lookups, spinlocks on reorder buffers.
- Integration role: this file is the receive-side boundary between Intel firmware metadata and the Linux wireless stack. It also feeds adjacent subsystems such as time sync/PTP, firmware debug triggers, checksum offload, beacon-energy correction, and monitor/sniffer export.
- Risks:
  - Very branchy firmware-version/device-family handling; easy to regress one generation while fixing another.
  - Replay/duplicate/AMSDU/AMPDU logic is subtle, especially queue-0 exceptions, subframe PN reuse, and 9000-family AMSDU address fixes.
  - Extensive endian/bitfield decoding means silent metadata corruption is possible if struct layouts or masks drift.
  - Reorder-buffer correctness depends on lock/RCU discipline and exact NSSN/SN handling.
- Study notes:
  - Best reading path: `iwl_mvm_rx_mpdu_mq()` first, then `iwl_mvm_rx_crypto()`, `iwl_mvm_rx_fill_status()`, `iwl_mvm_create_skb()`, and finally reorder/release helpers.
  - Treat HE/EHT decode helpers as a second layer: they are mostly FW-to-radiotap field mapping, not RX control flow.
