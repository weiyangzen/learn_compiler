# Research: sources/bpf-next/drivers/net/wireless/ath/ath12k/dp_rx.c

Source group: `group-002740-33113f192490`
Grouped report: `Docs/researches/groups/group-002740-33113f192490_research.md`

## `sources/bpf-next/drivers/net/wireless/ath/ath12k/dp_rx.c`
- Purpose: main datapath RX implementation outside monitor mode. It handles buffer/ring setup, REO queue/TID management, RX undecapsulation, PPDU/rate derivation, fragment support, and final delivery to mac80211.
- Important symbols:
  - buffer lifecycle: `ath12k_dp_rx_bufs_replenish()`, `ath12k_dp_rxdma_*_setup/free()`, `ath12k_dp_rx_alloc()/free()`, `ath12k_dp_rx_htt_setup()`;
  - REO/TID control: `ath12k_dp_rx_peer_tid_setup()`, `_ampdu_start()`, `_ampdu_stop()`, `_peer_pn_replay_config()`, `_reo_cmd_list_cleanup()`, `_tid_del_func()`;
  - decap/undecap: `ath12k_dp_rx_h_undecap_*()`, `ath12k_get_dot11_hdr_from_rx_desc()`;
  - RX metadata: `ath12k_dp_rx_h_find_link_peer()`, `ath12k_dp_rx_h_rate()`, `ath12k_dp_rx_h_ppdu()`, `ath12k_dp_rx_deliver_msdu()`;
  - fragment handling: `ath12k_dp_rx_peer_frag_setup()`, `ath12k_dp_rx_h_undecap_frag()`, sort/get-PN helpers.
- Dependencies: HAL ops from `hal.h`, peer APIs from `dp_peer.*`, TX HTT setup, mac80211, DMA/SRNG infrastructure, WMI for REO queue programming.
- Integration role: this is the normal RX datapath core; it translates HAL descriptors and ring buffers into mac80211 frames and maintains HW reorder queues and fragment state.
- Risks:
  - many functions depend on strict lock ordering between `dp_lock`, `peer_lock`, `reo_rxq_flush_lock`, `reo_cmd_lock`;
  - REO queue teardown is multi-stage and async; memory ownership of `qbuf` spans command completion callbacks and cache flush lists;
  - undecap paths depend on subtle combinations of RX flags (`IV/MIC/ICV/MMIC stripped`) and decap type;
  - ring setup branches on `rxdma1_enable`, which materially changes monitor/refill topology.
- Study notes: this file mixes three concerns: ring setup, RX frame reconstruction, and REO queue lifecycle. For reading, track them separately.
