# Research: sources/bpf-next/drivers/net/wireless/mediatek/mt76/mt7996/main.c

Source group: `group-002843-613ac156e904`
Grouped report: `Docs/researches/groups/group-002843-613ac156e904_research.md`

## `sources/bpf-next/drivers/net/wireless/mediatek/mt76/mt7996/main.c`
- Purpose: mac80211-facing control plane. It implements most `ieee80211_ops` methods for interface/lifecycle/key/station/link/channel management, plus top-level PHY run/stop behavior, TSF operations, bitrate/antenna configuration, ethtool stats, radar background control, and forward-path offload setup.
- Important symbols/configuration:
  - PHY lifecycle: `mt7996_run()` enables NF sampling, RTS threshold, radio, channel RX path, thermal throttling/protection, starts watchdog work, and resets counters once. `mt7996_start()` mainly enables header translation and optional CP support; `mt7996_stop_phy()` disables a running PHY. `mt7996_stop()` is empty in this subset.
  - Interface/link allocation:
    - `get_free_idx()`, `get_omac_idx()`, `get_own_mld_idx()` choose hardware BSSID/OMAC/MLD indices.
    - `mt7996_vif_link_add()`, `mt7996_vif_link_remove()`, `mt7996_vif_link_destroy()`, `mt7996_change_vif_links()` manage per-link firmware objects, masks, WCIDs, and key replay for MLD/non-MLD VIFs.
  - Key handling: `mt7996_set_key()` validates supported ciphers and fans out across links; `mt7996_set_hw_key()` handles BIGTK/BIP special cases and invokes `mt7996_mcu_add_key()`.
  - Station/link lifecycle:
    - `mt7996_mac_sta_init_link()`, `mt7996_mac_sta_add/remove/change_links()`, `mt7996_mac_sta_event()`, `mt7996_sta_state()`.
    - Tracks default/secondary MLO links, per-link WCIDs, and firmware STA records.
  - Channel/BSS control:
    - `mt7996_set_channel()`, `mt7996_link_info_changed()`, `mt7996_vif_cfg_changed()`, `mt7996_channel_switch_beacon()`, `mt7996_post_channel_switch()`.
    - Handles beacon programming, rates tables, protection/slottime, OBSS/BSS color, TX power, DFS init, and counters reset.
  - TX entrypoint: `mt7996_tx()` selects link/WCID/PHY, rewrites MLD addresses for 802.11 frames, and delegates to `mt76_tx()`.
  - Aggregation/stats/offload: `mt7996_ampdu_action()`, `mt7996_get_stats()`, `mt7996_sta_statistics()`, ethtool helpers, `mt7996_net_fill_forward_path()`.
  - Time/config helpers: `__mt7996_get_tsf()`, `mt7996_get_tsf()`, `mt7996_set_tsf()`, `mt7996_offset_tsf()`, `mt7996_set_antenna()`, `mt7996_set_bitrate_mask()`, `mt7996_set_coverage_class()`, `mt7996_set_radar_background()`, `mt7996_set_eml_op_mode()`.
  - Exported integration point: `const struct ieee80211_ops mt7996_ops`.
- Dependencies:
  - Sits directly on mac80211/cfg80211 APIs: VIF/station state machines, chanctx, TWT, MLO link objects, TSF, ethtool, forward-path, and filtering callbacks.
  - Uses `mt76` for generic queue/channel/VIF/WCID primitives and `mt7996_mcu_*` for nearly all firmware-backed operations.
  - Relies on data structures initialized in `init.c` and runtime helpers in `mac.c`.
- Integration role:
  - This is the public driver surface mac80211 calls into. It translates framework events into mt7996/firmware actions and updates shared driver bookkeeping.
  - The file binds the whole driver together through `mt7996_ops`; understanding the ops table is the fastest way to map external events to internal paths.
- Risks:
  - MLO link management is the most fragile area: indices, masks, default/secondary link selection, offchannel link handling, and per-link key/STA/VIF teardown must stay consistent.
  - `mt7996_stop()` being empty means teardown responsibility is distributed elsewhere; any new start-time behavior must be checked for matching cleanup.
  - Key handling mutates firmware BSS/key state and sometimes beacons; BIGTK/BIP corner cases are security-sensitive.
  - Address rewriting in `mt7996_tx()` and special EAPOL handling in the TX-prep path create multiple places where MLD address semantics can drift.
- Study notes:
  - Read from the bottom `mt7996_ops` table upward to anchor each callback.
  - Separate concerns mentally into: PHY start/stop, VIF/link management, STA/link management, channel/BSS changes, and misc control/stat APIs.
  - The file often updates software masks/bookkeeping immediately around MCU calls; when tracing bugs, verify both the local mask mutation and the firmware command path.
