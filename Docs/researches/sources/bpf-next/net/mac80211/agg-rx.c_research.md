# Research: sources/bpf-next/net/mac80211/agg-rx.c

Source group: `group-004088-2efe4388cd35`
Grouped report: `Docs/researches/groups/group-004088-2efe4388cd35_research.md`

## `sources/bpf-next/net/mac80211/agg-rx.c`
- Purpose: RX-side A-MPDU block-ack session lifecycle, including AddBA parsing/response, reorder-buffer allocation, timeout handling, and stop paths.
- Important symbols: `__ieee80211_start_rx_ba_session()`, `__ieee80211_stop_rx_ba_session()`, exported helpers `ieee80211_stop_rx_ba_session()`, `ieee80211_manage_rx_ba_offl()`, `ieee80211_rx_ba_timer_expired()`, plus AddBA extension helpers.
- Dependencies: `sta_info`, `driver-ops`, timers, RCU, workqueueing on `sta->ampdu_mlme.work`, and management frame encoding/parsing APIs (`ieee80211_mgmt_ba`, `ieee80211_11_parse_elems`, `ieee80211_send_delba`).
- Integration role: arbitrates between firmware-offloaded reordering (`SUPPORTS_REORDERING_BUFFER`) and mac80211-owned reorder state, and bridges peer ADDBA frames to driver `ampdu_action()` callbacks.
- Risks/study notes: concurrency is central: RCU-protected `tid_rx`, timer teardown, and workqueue-driven state transitions must stay consistent; buffer-size handling is capability-dependent across HT/HE/EHT/S1G and easy to regress.
