# Research: sources/bpf-next/drivers/net/wireless/ath/ath9k/htc_drv_txrx.c

Source group: `group-002762-2abde67ff459`
Grouped report: `Docs/researches/groups/group-002762-2abde67ff459_research.md`

## `sources/bpf-next/drivers/net/wireless/ath/ath9k/htc_drv_txrx.c`
Purpose: HTC-side TX/RX datapath. It maps mac80211 frames onto firmware headers/endpoints, tracks outstanding TX slots/status, throttles queues, converts firmware RX status to mac80211 RX status, and owns RX tasklet/buffer recycling.

- Important symbols/config:
  - Queue/slot management: `ath9k_htc_check_stop_queues()`, `ath9k_htc_check_wake_queues()`, `ath9k_htc_tx_get_slot()`, `ath9k_htc_tx_clear_slot()`.
  - TX encapsulation: `ath9k_htc_tx_mgmt()`, `ath9k_htc_tx_data()`, `ath9k_htc_tx_start()`.
  - TX completion path: `ath9k_htc_txep()`, `ath9k_htc_txstatus()`, `ath9k_htc_tx_process()`, `ath9k_htc_tx_cleanup_timer()`, `ath9k_htc_tx_drain()`.
  - RX path: `ath9k_htc_rxep()`, `ath9k_rx_tasklet()`, `ath9k_rx_prepare()`, `ath9k_host_rx_init()`, `ath9k_htc_calcrxfilter()`.

- Dependencies/integration:
  - Endpoint IDs come from HTC service connection in `htc_drv_init.c`.
  - Uses rate/filter/crypto helpers from the common ath9k stack (`ath9k_cmn_*`, `ath9k_htc_err_stat_rx`, `ath_cmn_process_fft`).
  - Hands packets/status to mac80211 via `ieee80211_rx()` and `ieee80211_tx_status_skb()`.

- Integration role:
  - TX frames get a driver-private HTC header with `cookie` slot IDs; later TX status events match by `(epid,cookie)` rather than direct pointer identity.
  - RX frames arrive as firmware status header + payload; the driver validates lengths/key indexes, strips the HTC RX header, and translates PHY/MCS/band/RSSI metadata.
  - Cleanup timer is a recovery path for out-of-order or missing TX status events, using `pending_tx_events` plus timestamp-based queue scavenging.

- Risks/study notes:
  - TX queue ordering is partly per-endpoint SKB queue plus asynchronous WMI status matching; read cleanup logic carefully to understand timeout behavior.
  - `ath9k_rx_prepare()` treats malformed length/status conservatively and drops before mac80211; this is the main boundary validation for firmware RX data.
  - `ath9k_tx_cleanup()` is empty; actual teardown is centralized in `ath9k_htc_tx_drain()`.
  - `get_hw_qnum()` remaps mac80211 queue numbering to hardware AC queues in a non-obvious order; `conf_tx` in `htc_drv_main.c` depends on this mapping.
