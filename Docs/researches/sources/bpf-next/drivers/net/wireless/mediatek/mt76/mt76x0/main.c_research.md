# Research: sources/bpf-next/drivers/net/wireless/mediatek/mt76/mt76x0/main.c

Source group: `group-002836-76d6c08fa83e`
Grouped report: `Docs/researches/groups/group-002836-76d6c08fa83e_research.md`

## `sources/bpf-next/drivers/net/wireless/mediatek/mt76/mt76x0/main.c`
- Purpose: small common runtime control layer handling channel changes, SAR power updates, and mac80211 config changes.
- Important symbols: `mt76x0_set_channel`, `mt76x0_set_sar_specs`, `mt76x0_config`.
- Dependencies: mac80211 config callbacks, shared `mt76` SAR helpers, and PHY/channel functions in `phy.c` and `mt76x02`.
- Integration role: bridges mac80211 change notifications to hardware actions while holding the device mutex where needed.
- Risks: monitor filter logic is easy to misread because it toggles `PROMISC` based on `IEEE80211_CONF_MONITOR`; channel updates are split between `mt76_update_channel` and later guarded work.
- Study notes: this is the control-plane glue, not the heavy logic. Most real work is delegated into shared code or PHY-specific helpers.
