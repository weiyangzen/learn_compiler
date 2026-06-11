# Research: sources/bpf-next/drivers/net/wireless/ti/wlcore/ps.c

Source group: `group-002917-42a1a3b34578`
Grouped report: `Docs/researches/groups/group-002917-42a1a3b34578_research.md`

## `sources/bpf-next/drivers/net/wireless/ti/wlcore/ps.c`
- Purpose: station/AP power-save helpers, both firmware-side station PS mode changes and AP-side per-link mac80211 PS transitions.
- Important symbols/configuration: `wl1271_ps_set_mode()` maps driver PS mode requests to wake-up conditions, firmware PS command, and optional BET enablement for low-rate 2.4 GHz links. `wl12xx_ps_link_start()` / `wl12xx_ps_link_end()` synchronize AP client sleep state with mac80211 and `wl->ap_ps_map`.
- Dependencies: uses ACX/command helpers (`wl1271_acx_wake_up_conditions`, `wl1271_cmd_ps_mode`, `wl1271_acx_bet_enable`) and tx queue accounting (`wl1271_ps_filter_frames`, `wl1271_handle_tx_low_watermark`).
- Integration role: called from core state logic in `main.c` when entering station PS, when firmware link-PS bitmaps change, and during firmware-switch preparation.
- Risks: `wl1271_ps_filter_frames()` drains queued packets and reports them as filtered; queue counters must remain in sync with actual SKB queues. AP PS transitions rely on being able to resolve a live `ieee80211_sta` via stored MAC address.
- Study notes: distinguish station-global PS (`WLVIF_FLAG_IN_PS`) from AP per-client PS (`wl->ap_ps_map` / `wl->ap_fw_ps_map`); the former is firmware mode, the latter is host-side buffering policy.
