# Research: sources/bpf-next/net/mac80211/mesh_ps.c

Source group: `group-004092-8ed0af8f5e34`
Grouped report: `Docs/researches/groups/group-004092-8ed0af8f5e34_research.md`

## `sources/bpf-next/net/mac80211/mesh_ps.c`
Purpose: mesh power-save support. It tracks local and peer mesh PM modes, sets frame-level PM/PSL bits, manages mesh peer service periods (MPSP), and releases buffered traffic accordingly.

- Important symbols:
  - `mps_qos_null_get()` / `mps_qos_null_tx()` create and send QoS Null triggers/announcements.
  - `ieee80211_mps_local_status_update()` computes the interface-wide non-peer PM mode based on peering activity and per-peer sleep modes.
  - `ieee80211_mps_set_sta_local_pm()` changes local PM toward one peer and may send an announcement frame.
  - `ieee80211_mps_set_frame_flags()` writes the PM bit and mesh PS level into outgoing headers.
  - `ieee80211_mps_sta_status_update()` maps peer/non-peer PM into buffering flags like `WLAN_STA_PS_STA`, `WLAN_STA_MPSP_OWNER`, `WLAN_STA_MPSP_RECIPIENT`.
  - MPSP flow is driven by `ieee80211_mpsp_trigger_process()`, `mpsp_trigger_send()`, `mps_frame_deliver()`, and `ieee80211_mps_frame_release()`.
- Dependencies/configuration:
  - Consumes mesh peer state (`plink_state`, `local_pm`, `peer_pm`, `nonpeer_pm`) and standard PS buffers (`ps_tx_buf`, `tx_filtered`).
  - Uses TIM/awake-window elements from parsed beacons/probe responses.
- Integration role:
  - Called from TX preparation (`ieee80211_mps_set_frame_flags()`), RX path (`ieee80211_mps_rx_h_sta_process()`), peer-link changes, and buffered-frame release on neighbor updates.
  - Couples power-save behavior to beacon update decisions through `BSS_CHANGED_BEACON`.
- Risks:
  - `ieee80211_mps_local_status_update()` uses boolean-negation comparisons like `!ifmsh->ps_peers_light_sleep != !light_sleep_cnt`; correct but easy to misread.
  - MPSP ownership/recipient flag handling is stateful and distributed between TX-status and RX processing; missing an ACK/status path could strand buffered frames.
  - `mps_frame_deliver()` rewrites `MoreData`/`EOSP` bits across collected SKBs; ordering assumptions matter.
- Study notes:
  - Focus on the two layers of PM state: per-peer (`local_pm`/`peer_pm`) vs interface-wide non-peer PM.
  - The QoS Null helpers are the key protocol mechanism for both PM advertisement and MPSP triggering.
