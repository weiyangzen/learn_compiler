# Research: sources/bpf-next/drivers/net/wireless/mediatek/mt76/mt7925/main.c

Source group: `group-002841-86e58d019b81`
Grouped report: `Docs/researches/groups/group-002841-86e58d019b81_research.md`

## `sources/bpf-next/drivers/net/wireless/mediatek/mt76/mt7925/main.c`
- Purpose: High-level mac80211-facing driver logic for MT7925: capability advertisement, interface/STA/link lifecycle, PM, ROC, scanning, CSA, channel-context management, and the exported `ieee80211_ops`.
- Important symbols/deps: `mt7925_init_he_caps()`/`mt7925_init_eht_caps()`/`mt7925_init_mlo_caps()` advertise PHY features; `mt7925_mac_link_bss_add()`, `mt7925_mac_link_sta_add()`, `mt7925_mac_sta_add_links()/remove_links()`, and `mt7925_change_vif_links()/change_sta_links()` implement MLO-aware interface and station management; `mt7925_ops` binds everything into mac80211, including scan, ROC, SAR, PM, and channel-switch hooks.
- Integration/risk/study: This file is the policy/control-plane glue above `mac.c` and `mcu.c`. The heaviest audit surface is MLO state management: multiple paths allocate/free per-link `mconf`/`mlink` objects under RCU, synchronize ROC/channel context, and manually unwind partial failures.
