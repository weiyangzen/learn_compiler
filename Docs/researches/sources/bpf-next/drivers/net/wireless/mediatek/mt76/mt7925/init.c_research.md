# Research: sources/bpf-next/drivers/net/wireless/mediatek/mt76/mt7925/init.c

Source group: `group-002841-86e58d019b81`
Grouped report: `Docs/researches/groups/group-002841-86e58d019b81_research.md`

## `sources/bpf-next/drivers/net/wireless/mediatek/mt76/mt7925/init.c`
- Purpose: Core hardware bring-up and deferred device registration for MT7925.
- Important symbols/deps: `mt7925_mac_init()` programs RX length/de-aggregation, clears WTBL admission counters, initializes both bands, and seeds fixed basic-rate tables; `mt7925_init_hardware()` retries MCU/EEPROM/MAC init with `mt792x_init_reset()` on failure; `mt7925_register_device()` initializes workers, PM state, wiphy capabilities, queues `init_work`, and `mt7925_init_work()` completes firmware registration, debugfs, thermal, and deep-sleep setup.
- Integration/risk/study: This file turns a transport-probed `mt792x_dev` into a registered mac80211 device through deferred work. Visible oddity worth checking: `sband_2g.sband.ht_cap.ampdu_density` is assigned twice in succession while the nearby 5 GHz block does not get a matching density write.
