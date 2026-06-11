# Research: sources/bpf-next/drivers/net/wireless/ath/ath9k/recv.c

Source group: `group-002763-f1b1fb13675c`
Grouped report: `Docs/researches/groups/group-002763-f1b1fb13675c_research.md`

## `sources/bpf-next/drivers/net/wireless/ath/ath9k/recv.c`
Purpose: RX data path. It allocates/maps RX buffers, manages legacy and EDMA RX rings/FIFOs, computes RX filters, stops/starts receive engines, preprocesses descriptor/status data, handles fragmentation/powersave/beacons/antenna diversity, and delivers frames to mac80211.

Important symbols/configuration:
- Buffer/ring setup: `ath_rx_init()`, `ath_rx_cleanup()`, `ath_startrecv()`, `ath_stoprecv()`.
- Legacy ring linking: `ath_rx_buf_link()`, `ath_rx_buf_relink()`, `ath_get_next_rx_buf()`.
- EDMA handling: `ath_rx_edma_init()`, `ath_rx_edma_buf_link()`, `ath_edma_get_next_rx_buf()`, `ath_edma_start_recv()`, `ath_edma_stop_recv()`.
- RX filter computation: `ath_calcrxfilter()`.
- RX processing: `ath9k_rx_skb_preprocess()`, `ath9k_antenna_check()`, `ath9k_apply_ampdu_details()`, `ath_rx_count_airtime()`, `ath_rx_tasklet()`.
- Powersave RX helpers: `ath_rx_ps_beacon()`, `ath_rx_ps()`.

Dependencies:
- DMA mapping APIs, skb APIs, mac80211 RX status and delivery functions.
- MAC-layer descriptor parsing from `ath9k_hw_rxprocdesc()` / `ath9k_hw_process_rxdesc_edma()`.
- Common ath helpers for rate/RSSI/postprocess/decrypt handling, DFS/spectral, dynamic ACK, beacon sync, channel-context events.

Integration role:
- This is the main consumer of descriptor ABI from `mac.c`/`mac.h`.
- It feeds survey/ANI/powersave/airtime side effects while moving frames into mac80211.
- RX filter decisions reflect current opmode, scan state, channel width, monitor mode, DFS, dynack, and multi-vif/channel-context state.

Risks:
- Legacy ring handling includes corruption heuristics and self-link avoidance; mistakes can leak buffers or drop valid frames.
- Fragment reassembly is limited to a simple chained-buffer model; malformed or excessive fragments are dropped.
- RX powersave logic mutates `ps_flags` based on beacon/CAB/PS-Poll semantics; ordering errors can strand the chip awake or asleep.
- EDMA and non-EDMA paths are materially different and must stay behaviorally aligned.

Study notes:
- Start with `ath_rx_tasklet()` and jump outward to helper functions as needed.
- Track ownership transitions of `bf->bf_mpdu` and DMA mappings carefully; that is the core safety invariant.
- `ath_calcrxfilter()` is a good summary of what the driver wants the hardware to accept in each runtime mode.
