# Research: sources/bpf-next/drivers/net/wireless/ath/ath12k/dp_mon.c

Source group: `group-002740-33113f192490`
Grouped report: `Docs/researches/groups/group-002740-33113f192490_research.md`

## `sources/bpf-next/drivers/net/wireless/ath/ath12k/dp_mon.c`
- Purpose: monitor-path RX support for ath12k. It allocates/replenishes monitor buffers, reconstructs MSDUs/MPDUs from monitor rings, fills `ieee80211_rx_status`/radiotap metadata, delivers monitor RX to mac80211, and updates per-peer monitor statistics.
- Important symbols:
  - `ath12k_dp_rx_alloc_mon_status_buf()`, `ath12k_dp_mon_buf_replenish()`, `ath12k_dp_mon_status_bufs_replenish()`: DMA-map SKBs, assign `idr` buffer IDs, and populate HAL refill rings.
  - `ath12k_dp_mon_fill_rx_stats_info()` / `ath12k_dp_mon_fill_rx_rate()`: translate PPDU info into mac80211 band/bw/encoding/rate state.
  - `ath12k_dp_mon_rx_merg_msdus()`: merges monitor MSDUs for `RAW` and `NATIVE_WIFI` decap paths; uses `frag_list` for multi-buffer raw frames.
  - `ath12k_dp_mon_update_radiotap()`: emits HE/HE-MU/EHT/EHT-USIG radiotap state, including TLV-at-end handling for EHT.
  - `ath12k_dp_mon_rx_update_peer_su_stats()` / `_mu_stats()` / `_process_ulofdma()`: extend peer RX stats from monitor PPDU/user data.
- Dependencies: HAL RX descriptor accessors and ring APIs, `dp_rx.h` decap helpers, peer lookup helpers from `dp_peer.c`, mac80211 radiotap/rx-status structures, DMA mapping, `idr`, `sk_buff`.
- Integration role: this is the monitor-side sibling to normal RX in `dp_rx.c`; it bridges firmware/HAL monitor PPDU metadata into mac80211 monitor delivery and debug/statistics paths.
- Risks:
  - heavy lock/ownership sensitivity around `idr_lock`, `dp_lock`, `data_lock`, and `srng->lock`;
  - several paths mutate `ppdu_info` in-place while accumulating stats (`nss`, `mcs`, `tid` normalization for legacy/HT), which can surprise later consumers;
  - `ath12k_dp_mon_rx_merg_msdus()` has error paths around mixed `skb_push`/`skb_put`/linked-buffer handling that are easy to regress;
  - band/channel fallback relies on `ar->rx_channel` when metadata is incomplete.
- Study notes: compare its rate/band translation with `ath12k_dp_rx_h_ppdu()` and `ath12k_dp_rx_h_rate()` in `dp_rx.c`; the logic is similar but not identical, especially for EHT/HE radiotap handling and monitor-specific payload offsets.
